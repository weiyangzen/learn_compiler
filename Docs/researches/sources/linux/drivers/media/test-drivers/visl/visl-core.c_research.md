# Research: sources/linux/drivers/media/test-drivers/visl/visl-core.c

## Purpose
`visl-core.c` is the core platform-driver and V4L2 registration layer for the VISL virtual stateless decoder. It declares module parameters, builds codec control sets, creates per-file decoder contexts, registers the mem2mem video node and media controller, and tears everything down when the platform device is removed.

## Important APIs/Data Structures
The file exports the codec control bundles `visl_fwht_ctrls`, `visl_mpeg2_ctrls`, `visl_vp8_ctrls`, `visl_vp9_ctrls`, `visl_h264_ctrls`, `visl_hevc_ctrls`, and `visl_av1_ctrls`. Each bundle is an array of `struct visl_ctrl_desc` entries wrapping V4L2 stateless codec control IDs and, for controls such as H.264 decode mode, HEVC entry point offsets, or AV1 tile group entries, range or dimension metadata.

The context-facing helpers `visl_find_control()`, `visl_find_control_data()`, and `visl_control_num_elems()` provide shared lookup access to the per-context V4L2 control handler. The driver-facing structures are `visl_fops`, `visl_videodev`, `visl_m2m_ops`, and `visl_m2m_media_ops`, tying open/release/ioctl/mmap/poll, mem2mem execution, and media request validation together.

Module parameters control tracing and behavior: `visl_debug`, `visl_transtime_ms`, frame-limited dprintk windows, debugfs bitstream retention and range, and `tpg_verbose`.

## Control Flow
Module initialization registers a static platform device and platform driver. `visl_probe()` allocates `struct visl_dev`, registers the V4L2 device, initializes the mem2mem device, configures the media device, registers the video node, registers the mem2mem media controller, registers the media device, and optionally initializes debugfs.

Opening the video node allocates `struct visl_ctx`, allocates the TPG string buffer, initializes a V4L2 file handle, installs all controls from all coded format descriptors, creates the mem2mem context with `visl_queue_init()`, initializes the queue mutex, and sets default formats. Release frees the test pattern generator, file handle, controls, mem2mem context, TPG string buffer, and context.

Removal unregisters the media device/controller if present and unregisters the video device. Final device release unregisters the V4L2 device, releases the mem2mem device, cleans up the media device and debugfs, and frees `struct visl_dev`.

## Dependencies
This file depends on Linux platform devices, V4L2 core, V4L2 controls, V4L2 mem2mem, media controller support, and debugfs. It depends on local VISL modules for queue/ioctl behavior (`visl-video.h`), decoder execution (`visl-dec.h`), and optional debugfs (`visl-debugfs.h`).

## Integration Points
`visl_m2m_ops.device_run` points to `visl_device_run()` from `visl-dec.c`. `visl_m2m_media_ops.req_validate` points to `visl_request_validate()` from `visl-video.c`. `visl_open()` passes `visl_queue_init()` into `v4l2_m2m_ctx_init()`. Format descriptors in `visl-video.c` reference the control bundles declared here.

## Risks
The control handler registers controls for every supported codec on every context, so additions must keep control IDs, dimensions, and format descriptors in sync. The debugfs initialization failure is intentionally non-fatal, which means bitstream tracing can silently be unavailable except for debug logging. Error paths rely on V4L2/video-device release callbacks; changing registration order can introduce double-free or leak risks.

## Test/Build Signals
Build coverage depends on `CONFIG_VIDEO_VISL`, V4L2 mem2mem, media controller, and optional `CONFIG_VISL_DEBUGFS`. Runtime signals include successful creation of `/dev/video*`, media graph registration, per-context open/release, request validation through the media controller, and codec controls visible through V4L2 control enumeration.
