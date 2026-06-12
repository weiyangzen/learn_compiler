# Research: sources/linux/drivers/media/platform/samsung/exynos4-is/fimc-isp-video.h

## Purpose
This header declares the ISP video DMA capture interface used by the FIMC-IS ISP subdevice and interrupt path. It also provides empty inline fallbacks when ISP DMA capture is not built.

## Important APIs/Data Structures
The exported API consists of `fimc_isp_video_device_register()`, `fimc_isp_video_device_unregister()`, and `fimc_isp_video_irq_handler()`. The functions operate on `struct fimc_isp`, `struct fimc_is`, `struct v4l2_device`, and `enum v4l2_buf_type`, all defined elsewhere.

## Control Flow
With `CONFIG_VIDEO_EXYNOS4_ISP_DMA_CAPTURE`, callers register or unregister the capture video device and route ISP interrupts into the video buffer completion handler. Without that config, registration returns success and the IRQ handler becomes a no-op, allowing the ISP subdev to build without a video DMA node.

## Dependencies
The header includes videobuf2 V4L2 definitions and `fimc-isp.h`, so it depends on the ISP structure definitions and the V4L2 buffer type enum. It is included by `fimc-isp.c` and the video implementation file.

## Integration Points
`fimc_isp_subdev_registered()` calls the register function after the ISP subdevice is registered with the top-level V4L2 device. `fimc_isp_irq_handler()` calls the IRQ helper after clearing firmware interrupt state.

## Risks
The inline stubs deliberately hide absence of DMA capture support; code paths that expect a usable video node must check build configuration or media topology. Header guard naming uses `FIMC_ISP_VIDEO__`, which is unusual but functional.

## Test/Build Signals
The main build signal is whether both ISP-only and ISP-DMA-capture configurations compile. Runtime topology should show no ISP DMA capture node when the config is disabled and a registered capture node when enabled.
