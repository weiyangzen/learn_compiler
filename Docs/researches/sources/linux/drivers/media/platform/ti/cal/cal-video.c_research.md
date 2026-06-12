# Research: sources/linux/drivers/media/platform/ti/cal/cal-video.c

## Purpose
This file implements the user-facing V4L2 video node for the TI Camera Access Layer capture contexts. It bridges userspace ioctls and videobuf2 queues to the CAL context functions implemented in `cal.c`, supporting both a legacy video-node-centric API and a media-controller-centric API selected by `cal_mc_api`.

## Important APIs/Data Structures
The file operates on `struct cal_ctx`, `struct cal_buffer`, `struct cal_dmaqueue`, `struct v4l2_format`, `struct vb2_queue`, and `struct video_device` from `cal.h`. The legacy helpers `find_format_by_pix()`, `find_format_by_code()`, `__subdev_get_format()`, and `__subdev_set_format()` map CAL pixel formats to source-subdevice media-bus formats. `cal_ioctl_legacy_ops` exposes input, frame-size, frame-interval, parameter, control-event, and vb2 ioctls. `cal_ioctl_mc_ops` exposes the media-controller capture format interface and vb2 ioctls. `cal_video_qops` wires queue setup, buffer preparation, queuing, start, and stop streaming.

## Control Flow
Format negotiation starts in either legacy `cal_legacy_try_fmt_vid_cap()`/`cal_legacy_s_fmt_vid_cap()` or MC `cal_mc_try_fmt_vid_cap()`/`cal_mc_s_fmt_vid_cap()`. Legacy mode queries and sets the upstream source subdevice format directly, while MC mode trusts the media graph and only stores the requested capture-node format. Buffer setup enforces at least three queued buffers, one contiguous DMA plane, and a plane size matching `ctx->v_fmt.fmt.pix.sizeimage`.

On stream start, `cal_start_streaming()` verifies that the context has a connected remote pad, starts the media pipeline, resolves the PHY in MC mode, validates that the video-node format matches the CAMERARX source pad, prepares the hardware context, removes the first queued buffer as `dma.active`, powers the device, sets the initial DMA address, starts the CAL context, and enables the CAMERARX stream. Stop reverses the sequence: stop context DMA, disable subdev streams, drop runtime PM, unprepare the context, release queued/pending/active buffers as errors, and stop the pipeline.

## Dependencies
The file depends on V4L2 core APIs, media-controller pipeline APIs, videobuf2 DMA-contig memory operations, and CAL internals from `cal.h`. It calls source subdevice pad and video operations in legacy mode and CAMERARX subdevice stream operations in both modes. It relies on `cal_ctx_prepare()`, `cal_ctx_start()`, `cal_ctx_stop()`, `cal_ctx_unprepare()`, and `cal_ctx_set_dma_addr()` from `cal.c`.

## Integration Points
`cal_ctx_v4l2_init()` initializes the vb2 queue and video entity, and `cal_ctx_v4l2_register()` registers the video node after async subdevices bind. Media links differ by mode: legacy mode creates an immutable link from the assigned CAMERARX source pad, while MC mode creates selectable links from all CAMERARX source pads to all video nodes with default links enabled for matching context/PHY pairs.

## Risks
The stream path assumes enough queued buffers exist because `q->min_queued_buffers` is three and then takes the first list entry. Format mismatch handling returns `-EPIPE` after pipeline start, so error unwinding must keep buffers and media pipeline state consistent. Legacy mode depends on source subdevices honoring requested media-bus codes; if a subdevice silently changes code, set-format fails. MC mode relies on graph validation and `cal_video_check_format()`, so stale media pad state can block streaming.

## Test/Build Signals
Relevant build signals are successful compilation of the CAL driver with V4L2, media controller, and videobuf2 DMA-contig support. Runtime signals include successful `/dev/video*` registration, `VIDIOC_ENUM_FMT`, `VIDIOC_S_FMT`, `VIDIOC_REQBUFS`, `STREAMON`, and clean `STREAMOFF`. With `cal_debug >= 4`, `cal_quickdump_regs()` output can confirm register programming after stream start.
