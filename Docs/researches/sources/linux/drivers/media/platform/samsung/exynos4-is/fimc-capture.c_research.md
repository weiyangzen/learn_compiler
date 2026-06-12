# Research: sources/linux/drivers/media/platform/samsung/exynos4-is/fimc-capture.c

## Purpose
This file implements the FIMC camera-capture side: the capture video node, the FIMC processing subdevice, media-link setup, format/crop negotiation, vb2 queue handling, stream start/stop, suspend/resume cleanup, and interrupt-time capture buffer rotation.

## Important APIs/data structures
Key exported APIs are `fimc_capture_irq_handler()`, `fimc_capture_suspend()`, `fimc_capture_resume()`, `fimc_sensor_notify()`, `fimc_initialize_capture_subdev()`, and `fimc_unregister_capture_subdev()`. Important internal tables are `fimc_capture_qops`, `fimc_capture_fops`, `fimc_capture_ioctl_ops`, `fimc_sd_media_ops`, and `fimc_subdev_pad_ops`. The main state is `struct fimc_dev`, `struct fimc_vid_cap`, `struct fimc_ctx`, `struct fimc_frame`, and `struct fimc_vid_buffer`.

## Control flow
Initialization creates a FIMC subdev with camera sink, FIFO sink, and source pads. When the subdev is registered, it creates both the mem2mem node and capture video node. Capture open powers the device, opens the media pipeline on first user, and applies a default format. Format setting negotiates with the pipeline unless userspace controls subdevs directly, then updates frame bounds, payload sizes, and JPEG transparent-transfer state. Stream-on starts a media pipeline, captures sensor/source configuration, validates formats for user-subdev mode, then enters vb2 streaming. Queued buffers are either programmed directly into hardware slots or added to a pending list. IRQ handling completes active buffers, schedules pending buffers, updates metadata-plane buffers for compressed formats, applies deferred configuration, and stops capture when too few buffers remain.

## Dependencies
The file depends on V4L2 video/subdev/media-controller APIs, vb2 DMA-contiguous queues, FIMC core structures, FIMC register helpers, common sensor discovery, and media-device pipeline helpers.

## Integration points
It is the bridge between sensor/CSIS/FIMC-IS media pipelines and the FIMC capture video node. It registers the capture node inside the FIMC subdev registered callback, inherits sensor controls when applicable, and uses `fimc_pipeline_call()` to open, close, and stream upstream devices.

## Risks
The file has many lock domains: graph locks, `fimc->lock`, `fimc->slock`, and vb2 queue locking. Buffer ownership during suspend/resume is delicate because active buffers are moved back to pending rather than completed. JPEG/user-defined formats bypass scaling/cropping and depend on frame descriptors from the sensor. Format negotiation loops through upstream subdevs and can fail with `-EPIPE` on any mismatch.

## Test/build signals
Build signals require FIMC core, register, media-device, common helper, vb2, and V4L2 subdev APIs. Runtime signals include capture node registration, media links accepting one active input, default 640x480 YUYV configuration, `VIDIOC_S_FMT`/selection bounds behavior, stream-on validation, buffer completion sequence numbers, sensor EOF notification handling, and suspend/resume with queued buffers.
