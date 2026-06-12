# Research: sources/linux/drivers/media/platform/ti/omap/omap_vout.c

## Purpose
Implements the legacy OMAP V4L2 video-output driver. It exposes one or two `/dev/video*` output devices backed by OMAP DSS video overlays, accepts streamed output buffers through videobuf2, configures crop/window/framebuffer state, and optionally routes buffers through VRFB so DSS can display rotated or mirrored frames.

## Important APIs/data structures
- `struct omap_vout_device` from `omap_voutdef.h` is the per-video-node state: V4L2 format/crop/window/fbuffer, controls, VB2 queue, DSS overlay list, DMA queue, current/next buffers, VRFB metadata, and interrupt state.
- `omap_formats[]` lists the supported output formats: RGB565, RGB32, RGB24, YUYV, and UYVY.
- V4L2 ioctl entry points include query/enum/get/try/set output format, overlay format, selection crop, framebuffer, and output selection callbacks in `vout_ioctl_ops`.
- VB2 callbacks are `omap_vout_vb2_queue_setup()`, `omap_vout_vb2_prepare()`, `omap_vout_vb2_queue()`, `omap_vout_vb2_start_streaming()`, and `omap_vout_vb2_stop_streaming()`.
- DSS-facing helpers include `video_mode_to_dss_mode()`, `omapvid_setup_overlay()`, `omapvid_init()`, and `omapvid_apply_changes()`.

## Control flow
- Driver load uses `late_initcall(omap_vout_init)`, which probes the platform driver with `omap_vout_probe()`.
- Probe waits for DSS, initializes DSS compatibility, collects displays, overlays, and managers, enables attached displays, registers a `v4l2_device`, then calls `omap_vout_create_video_devices()`.
- Each video device is allocated, associated with a DSS video overlay, initialized with default QVGA RGB565 format, crop/window defaults, controls, and a VB2 DMA-contig output queue, optionally sets up VRFB contexts, and is registered with V4L2.
- Format ioctls clamp dimensions, reject RGB24 when rotation/mirroring is active, compute bytes per pixel, update framebuffer dimensions from the attached display, and reset crop/window defaults.
- Streaming starts by selecting the first queued buffer, calculating crop/VRFB offset, setting up VRFB buffers when needed, programming overlay info with the current buffer address, registering a DISPC ISR mask, applying the manager, and enabling DSS overlays.
- The DISPC ISR validates the display interrupt type, completes the old current buffer, pulls the next queued buffer, updates overlay address/configuration, and applies manager changes. Interlaced VENC output has additional field-id handling.
- Streaming stop unregisters the ISR, disables overlays, applies the manager, and returns queued/current buffers with error state.
- Remove unregisters V4L2 devices, releases VRFB contexts and static buffers, disables displays, drops DSS references, and frees driver state.

## Dependencies
Depends on V4L2 core, V4L2 controls/events/ioctls, videobuf2 DMA-contig memory, OMAP DSS overlay/display/manager APIs, DISPC ISR registration, optional OMAP VRFB support, and the local `omap_voutlib` and `omap_vout_vrfb` helpers.

## Integration points
Applications interact through V4L2 output streaming, overlay, crop selection, framebuffer, rotation, vflip, and background-color controls. The driver integrates with DSS by configuring `struct omap_overlay_info` and applying overlay managers. It delegates crop/window math and buffer allocation helpers to `omap_voutlib.c`, and delegates rotated buffer preparation and offset calculation to `omap_vout_vrfb.c` when `rotation_type == VOUT_ROT_VRFB`.

## Risks
The code assumes DSS overlay indices and platform resource counts match legacy video1/video2 expectations. RGB24 is unsupported with rotation but must be rejected consistently before streaming. ISR buffer transitions rely on `vbq_lock` and correctly maintained `cur_frm`/`next_frm` state. Display-specific interrupt filtering can drop frame completion if a manager/display type is misdetected. Several error paths return buffers as queued or error after partially programming DSS, so start-streaming cleanup is a sensitive path.

## Test/build signals
Build coverage requires the OMAP vout driver and matching DSS/VRFB headers. Runtime signals include successful video node registration, `VIDIOC_S_FMT`/selection behavior, `REQBUFS`/`QBUF`/`STREAMON` output, frame sequence and timestamps advancing on `DQBUF`, DSS overlay enable/disable without errors, and rotated/mirrored output when VRFB is enabled.
