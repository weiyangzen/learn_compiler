# Research: sources/linux/drivers/staging/media/imx/imx-media-capture.c

## Purpose

`imx-media-capture.c` implements the V4L2 video capture node used by the i.MX media controller. It bridges a source subdevice pad, usually the CSI IDMAC output, to a `/dev/video*` capture device with videobuf2 DMA-contiguous buffers. It supports both a media-controller centric API and a legacy pre-MC API selected at initialization.

## Important APIs and Data Structures

`struct capture_priv` owns the capture node state: `imx_media_video_dev`, source subdevice/pad, `vb2_queue`, ready buffer list, queue spinlock, V4L2 control handler, and `legacy_api` mode. `struct imx_media_video_dev` carries the exported video node, active `v4l2_pix_format`, compose rectangle, and selected `imx_media_pixfmt`.

The public API is `imx_media_capture_device_init()`, `imx_media_capture_device_register()`, `imx_media_capture_device_unregister()`, `imx_media_capture_device_remove()`, `imx_media_capture_device_next_buf()`, and `imx_media_capture_device_error()`. These are exported for CSI and other capture-producing subdevices.

Important ioctl tables are `capture_ioctl_ops` for MC-centric operation and `capture_legacy_ioctl_ops` for legacy enumeration, standard, frame interval, and parameter operations. Buffering is handled by `capture_qops`.

## Control Flow

Initialization allocates `capture_priv`, allocates a `video_device`, sets file and ioctl operations, initializes one sink media pad, and prepares a `VB2_MMAP | VB2_DMABUF` DMA-contiguous queue. Registration obtains the parent `imx_media_dev`, initializes the default pixel format from either the source subdevice or default UYVY 640x480, registers the video node, creates the source-pad-to-video-node media link, and adds the device to the media device's master video list.

Format negotiation uses `capture_find_format()` and `__capture_try_fmt()` to map source media bus codes to compatible memory formats, normalize interlaced fields, calculate stride and size through `imx_media_mbus_fmt_to_pix_fmt()`, and reject changes while the vb2 queue is busy. At stream start, `capture_validate_fmt()` asks the source subdevice for its active format and verifies width, height, and color-space compatibility before calling `imx_media_pipeline_set_stream(..., true)`. At stream stop it disables the pipeline and returns queued buffers with error state.

During capture, producer subdevices pull queued buffers with `imx_media_capture_device_next_buf()`. The capture node itself only owns the ready queue and error notification; the hardware-facing CSI code fills buffers, timestamps them, and completes them.

## Dependencies

This file depends on V4L2 core, media controller, V4L2 subdev, V4L2 event, videobuf2 DMA-contiguous memory, and i.MX IPUv3 headers. Local dependencies come from `imx-media.h`, especially format helpers, pipeline streaming, `imx_media_buffer`, and `imx_media_video_dev`.

## Integration Points

CSI uses this capture node for its IDMAC output path and calls the exported buffer/error helpers from interrupt and timeout handling. `imx-media-dev-common.c` tracks registered video devices to propagate controls and events through pad reachability. Media links created here are later traversed by pipeline start/stop and control inheritance logic.

## Risks

The source format must stay consistent with the video node format; otherwise stream start fails with `-EPIPE`. Legacy and MC ioctl paths have different behavior, so changes in format enumeration can affect old userspace. Buffer memory is limited per queue by `VID_MEM_LIMIT`, and a zero or malformed `sizeimage` from format conversion would make queue sizing unsafe. The capture node assumes the first media link on the video entity is the source link when pad-video-device reachability is built by common code.

## Test and Build Signals

Build coverage should include `CONFIG_VIDEO_IMX_MEDIA` and the CSI provider that calls this API. Useful runtime signals are successful `/dev/video*` registration, media link creation, `VIDIOC_ENUM_FMT`, `VIDIOC_S_FMT`, `REQBUFS`, `STREAMON`, and `DQBUF` behavior. Negative tests should cover busy format changes, source/video format mismatch at stream start, EOF timeout propagation through `imx_media_capture_device_error()`, and both legacy and MC API modes.
