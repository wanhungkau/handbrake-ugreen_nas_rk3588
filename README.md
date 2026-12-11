# HandBrake RK3588（绿联 NAS 适配与 RKMPP 修复版）

本项目 Fork 自 [emcd39/handbrake-rk3588](https://github.com/emcd39/handbrake-rk3588)，针对 **Rockchip RK3588（ARM64）** 平台上的 **RKMPP 硬件编解码** 与 **RKRGA 硬件图像处理** 进行了关键 Bug 修复与实际转码链路验证。

> **⚠️ 设备适配说明**
> - 本项目所有修复与性能实测均在 **绿联 NAS DH4300 Plus（RK3588，ARM64，Linux 6.1）** 环境下完成。
> - 理论上其他搭载 **RK3588 / RK3588S** 且宿主机提供 `/dev/mpp_service`、`/dev/rga`、`/dev/dri`、`/dev/dma_heap` 设备节点的设备均可参考使用，但**其他同 SoC 机型及不同系统/内核版本需要自行测试，无法保证一定可用**。

---

## 一、相比上游做了哪些修复与优化

在绿联 DH4300 Plus 上对高码率 **4K 50fps 10-bit HEVC** 素材进行长时间硬解硬编测试时，定位并修复了以下 3 个底层问题：

1. **修复 RKMPP 恒定质量（`-q`）模式报错崩溃（`libhb/encavcodec.c`）**
   - **问题**：调用 `h265_rkmpp` / `h264_rkmpp` 并启用 `-q` 恒定质量时，HandBrake 传入小写 `rc_mode=cqp`，但内置 `ffmpeg-rockchip`（`libavcodec/rkmppenc.h`）注册的是大写 `"CQP"`，导致直接报 `Unable to parse "rc_mode" option value "cqp"` 并以 `exit code 3` 退出。
   - **修复**：将 `rc_mode` 修正为 `"CQP"`，`-q` 模式恢复正常（`mode fixqp`）。

2. **修复 4K 10-bit 素材触发 `RGA blit failed: -12` 卡死与冗余转换（`libhb/common.c`）**
   - **问题**：在 `AV_PIX_FMT_DRM_PRIME` 零拷贝管线下，HandBrake 对 10-bit 源默认选择 `p010le`。但 RK3588 `hevc_rkmpp` 10-bit 解码输出为 `NV15`（仅 RGA2 支持输入），而 `p010le` 仅 RGA3 支持，触发跨硬件单元转换失败（`RGA blit failed: -12`），导致成片播放 1 秒即卡住，且管线会额外插入多余的 `Format (format=nv12)` 滤镜。
   - **修复**：在 `pix_fmt_is_supported()` 中将 `AV_PIX_FMT_DRM_PRIME` 管线限定为 8-bit（`nv12`），由 RGA2 单次零拷贝完成 `NV15 -> NV12` 转换并直送 RKMPP 编码器。

3. **修复长视频硬解大面积丢帧（`libhb/decavcodec.c`）**
   - **问题**：开启 `--enable-hw-decoding rkmpp` 转码数分钟以上的 4K 10-bit 长视频时，出现 MPP DRM 帧缓冲池枯竭以及 `avcodec_send_packet()` 返回 `AVERROR(EAGAIN)` 后直接丢包的问题，导致成品丢失 **92%～99%** 画面。
   - **修复**：为 `AV_HWDEVICE_TYPE_RKMPP` 设置 `extra_hw_frames = 30`，并在 `decodeFrame()` 遇到 `AVERROR(EAGAIN)` 时先排空已解码帧再重试发送，彻底消除丢包与丢帧。

---

## 二、绿联 DH4300 Plus 实测对比

测试素材：**4K 50fps 10-bit HEVC（3840×2160，约 21 Mbps，时长 6 分 06 秒，共 18325 帧）** → **4K 50fps H.265 (RKMPP)**

| 测试方案 | 平均速度 | 耗时 | CPU 占用 | 温度 | VPU 解码 / 编码 | 输出帧数 | 结果 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| 修复前（软解 + RKMPP 硬编） | 27.0 fps | ~11 分钟 | 91% | 46 °C | 0% / 20% | 18325 / 18325 | 速度较慢、CPU 接近满载 |
| 修复前（RKMPP 硬解 + 硬编） | — | — | — | — | — | 112 ~ 1353 / 18325 | 丢掉 >92% 画面，或 RGA `-12` 卡死 |
| **修复后（RKMPP 硬解 + RGA + 硬编）** | **123 ~ 124 fps** | **2 分 28 秒** | **14%** | **43 °C** | **59% / 91%** | **18323 / 18325（0 dropped）** | 画面流畅无异常，CBR / VBR / AVBR / CQP 均通过 |

---

## 三、部署与使用参考

### 1. Docker 硬件设备映射要求（关键）

在 RK3588 NAS 上运行容器时，务必完整映射以下 4 个硬件设备节点及设备树路径（缺少 `/dev/dma_heap` 可能导致 4K DMA-BUF 分配异常）：

```yaml
volumes:
  - /sys/firmware/devicetree/base:/proc/device-tree:ro

devices:
  - /dev/dri:/dev/dri
  - /dev/rga:/dev/rga
  - /dev/mpp_service:/dev/mpp_service
  - /dev/dma_heap:/dev/dma_heap

privileged: true
```

### 2. 推荐 `HandBrakeCLI` 参数参考

- **4K 50fps 推荐：全硬件 + AVBR 可变码率（目标 18M，峰值 28M，下限 4M）**
  ```bash
  HandBrakeCLI -i input.mp4 -o output.mp4 -f av_mp4 \
    -e h265_rkmpp -b 18000 \
    -x rc_mode=AVBR:maxrate=28M:minrate=4M:bufsize=56M \
    --enable-hw-decoding rkmpp \
    --crop-mode none --all-audio -E copy --audio-fallback av_aac
  ```
  > 实测上述 6 分 06 秒 4K50p 素材在 AVBR 模式下平均速度 **123.2 fps**，最终平均码率 **13.4 Mbps**，画质平滑且省空间；若需固定画质档位也可直接使用 `-q 24`～`26`（CQP 模式）。

- **并发建议**：单路 4K 50p 已可将 RK3588 VPU 编码器跑到约 **91%**，批量转码 4K 素材时建议同时只跑 **1 个任务**。

---

## 四、致谢

- 特别感谢 **[@emcd39](https://github.com/emcd39)** 创建并维护 [emcd39/handbrake-rk3588](https://github.com/emcd39/handbrake-rk3588)，完成了 HandBrake 对 RK3588 RKMPP/RKRGA 的核心移植、CI 编译流与 Docker 镜像封装，本项目的所有修复与适配均建立在原作者工作的基础之上。
- 感谢 **[@nyanmisaka](https://github.com/nyanmisaka)** 维护的 [ffmpeg-rockchip](https://github.com/nyanmisaka/ffmpeg-rockchip) 与 Rockchip MPP / RGA 适配分支。
- 感谢 [HandBrake](https://handbrake.fr/) 官方开发团队与开源社区。

---

## License

遵循上游 HandBrake 项目的 **GPLv2** 开源协议（详见仓库内 `COPYING` / `LICENSE` 文件）。
