# Research: sources/linux/drivers/media/platform/samsung/exynos4-is/fimc-isp.c

## Purpose
This file implements the FIMC-IS ISP V4L2 subdevice. It manages ISP media pads, media-bus formats, power and streaming transitions into the FIMC-IS firmware, and ISP image-control mapping from V4L2 controls to firmware parameters.

## Important APIs/Data Structures
`fimc_isp_formats[]` describes supported raw Bayer formats. `fimc_isp_find_format()` is the public lookup helper. The subdev operations are grouped in `fimc_is_subdev_ops`, with pad, video, and core callbacks. Control handling is centered on `fimc_is_s_ctrl()` and `struct fimc_isp_ctrls`. Public lifecycle functions are `fimc_isp_subdev_create()` and `fimc_isp_subdev_destroy()`.

## Control Flow
Format negotiation clamps the sink pad to ISP limits and derives source pads from the sink dimensions minus CAC margins; the FIFO source uses a fixed YUV10 JPEG colorspace format. Active format changes are rejected while the media entity is streaming. Power-on resumes runtime PM, boots firmware, powers sub-IPs, and initializes hardware. Stream-on pushes pending parameters, changes firmware mode, requests hardware stream-on, and waits for `IS_ST_STREAM_ON`; stream-off requests hardware stream-off and waits for `IS_ST_STREAM_OFF`. Controls update ISP parameter structures and, if streaming, push parameters immediately.

## Dependencies
The file depends on FIMC-IS firmware command/parameter helpers, runtime PM, V4L2 subdev and control frameworks, and the ISP video registration interface from `fimc-isp-video.h`.

## Integration Points
The top-level media device registers this ISP subdevice via `register_fimc_is_entity()` in `media-dev.c`. The subdev registered callback attaches the media pipeline object to the ISP capture video node and registers the video device. Interrupt handling bridges firmware frame-done status into `fimc_isp_video_irq_handler()`.

## Risks
Power-off logic is sensitive to state-bit ordering and wait events. Format propagation subtracts fixed CAC margins, so very small sink dimensions rely on earlier clamping. Control code has a likely copy/paste concern in AWB lock handling where the second AA target is set to AE. The stream sequence assumes firmware state transitions occur within `FIMC_IS_CONFIG_TIMEOUT`.

## Test/Build Signals
Build requires the FIMC-IS driver stack and V4L2 control support. Runtime validation should cover subdev format enumeration, active/try format propagation across all three pads, control setting before and during streaming, firmware boot, stream-on/off timeout paths, and optional ISP DMA video registration.
