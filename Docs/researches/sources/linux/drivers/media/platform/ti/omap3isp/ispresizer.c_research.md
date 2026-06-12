# Research: sources/linux/drivers/media/platform/ti/omap3isp/ispresizer.c

## Purpose
`ispresizer.c` implements the OMAP3 ISP resizer V4L2 subdevice. It scales YUV422 frames between a sink pad and source pad, supports both video-port input and memory input, programs resizer hardware registers, and coordinates output/input video-buffer addresses with the generic ISP video queue layer.

## Important APIs/Data Structures
The public entry points are `omap3isp_resizer_init()`, `omap3isp_resizer_cleanup()`, entity registration/unregistration, `omap3isp_resizer_isr_frame_sync()`, `omap3isp_resizer_isr()`, `omap3isp_resizer_busy()`, suspend/resume, and `omap3isp_resizer_max_rate()`. The implementation operates on `struct isp_res_device` from `ispresizer.h`, including pad formats, crop state, resize ratios, memory input base address, stream state, stop waitqueue, and IRQ-protected crop fields. `filter_coefs` is the fixed 4-tap/7-tap coefficient set written through `resizer_set_filters()`.

## Control Flow
Initialization builds the V4L2 subdev, two pads, and two video nodes: an output-type input node for memory-to-memory reads and a capture-type output node for writes. Format negotiation runs through pad ops: sink formats are clamped to supported YUYV/UYVY media-bus codes and hardware size limits, while source formats are derived by `resizer_calc_ratios()` and the active crop rectangle. Streaming starts in `resizer_set_stream()`: the first enable powers the resizer subclock, configures registers, enables SBL read/write channels depending on memory or video-port input, and triggers one-shot execution when buffers are queued. IRQ handling completes buffers with `omap3isp_video_buffer_next()`, applies deferred crop updates at frame boundaries, and restarts single-shot memory-to-memory work when both sides have buffers.

## Dependencies
The file depends on Linux device/MM/module helpers, V4L2 subdevice and media-entity callbacks through included ISP headers, register definitions from `ispreg.h`, and video-buffer helpers from `ispvideo.h`. It writes ISP register blocks via `isp_reg_*()` helpers and controls clocks/SBL channels through OMAP3 ISP helper calls exposed by the local ISP core headers.

## Integration Points
The resizer is exposed as `MEDIA_ENT_F_PROC_VIDEO_SCALER` with a sink and source pad. `resizer_link_setup()` selects the input mode by inspecting enabled links: memory input through the resizer video input node or video-port input from another subdevice. `resizer_video_ops.queue` is called by `ispvideo.c` when a buffer appears on an empty queue, allowing the resizer to program input/output addresses and start hardware at the correct time. `resizer_link_validate()` updates the pipeline maximum data rate used by the wider ISP pipeline.

## Risks
The resize-ratio code is tightly coupled to TRM equations, tap-mode thresholds, phase constants, output-width alignment, and silicon revisions; small arithmetic changes can produce invalid crop/source combinations. Streaming paths are sensitive to lock ordering between `res->lock`, video queue locks, and pipeline locks. Memory-mode bandwidth throttling must avoid SBL overflow without making requested frame timing impossible. Deferred crop programming depends on frame-sync timing and correct `crop_offset` handling for 32-byte aligned memory addresses.

## Test/Build Signals
Build coverage comes from compiling the OMAP3 ISP driver with media/V4L2 and videobuf2 support. Runtime signals include successful media graph link validation, `VIDIOC_SUBDEV_S_FMT`, crop selection ioctls, STREAMON/STREAMOFF in both memory-to-memory and video-port modes, absence of resizer stop timeouts, and correct buffer completion from resizer IRQs. Debug register dumps from `resizer_print_status()` help confirm programmed sizes, offsets, ratios, and DMA addresses.
