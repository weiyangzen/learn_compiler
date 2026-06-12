# Research: sources/linux/drivers/staging/media/sunxi/cedrus/cedrus.c

## Purpose
This is the Cedrus platform driver and V4L2 mem2mem device core. It registers the video node/media device, creates per-file decoder contexts, initializes stateless codec controls, validates media requests, and maps device-tree compatible strings to hardware capabilities.

## Important APIs/Data Structures
- `cedrus_controls[]` lists stateless MPEG2, H.264, HEVC, and VP8 controls gated by capability bits.
- `cedrus_try_ctrl()` validates H.264/HEVC SPS constraints and adjusts HEVC bit depth/capture format before buffers are allocated.
- `cedrus_find_control_data()` and `cedrus_get_num_of_controls()` expose current request control payloads to codec setup code.
- `cedrus_probe()` and `cedrus_remove()` manage V4L2, media-controller, mem2mem, watchdog, and hardware setup/teardown.
- `cedrus_dt_match[]` maps Allwinner VE compatibles to `struct cedrus_variant` capability masks and module clock rates.

## Control Flow
Probe allocates `cedrus_dev`, calls `cedrus_hw_probe()`, registers V4L2 and mem2mem state, initializes the media device, registers the video device, and registers the mem2mem media controller. Open allocates a `cedrus_ctx`, initializes queues via `cedrus_queue_init()`, resets output/capture formats, and installs controls. Requests must contain exactly one buffer before `vb2_request_validate()` runs. Release unwinds mem2mem context, controls, file handle, and context memory.

## Dependencies
The file depends on V4L2 device/file/control APIs, media requests, V4L2 mem2mem, platform driver and OF match data, and shared helpers from `cedrus_video.c`, `cedrus_dec.c`, and `cedrus_hw.c`.

## Integration Points
The `cedrus_m2m_ops.device_run` callback points to `cedrus_device_run()`. `cedrus_video_device.ioctl_ops` points to `cedrus_ioctl_ops`. Runtime PM callbacks delegate to `cedrus_hw_suspend()` and `cedrus_hw_resume()`. Codec controls provide all metadata consumed by `cedrus_h264.c`, `cedrus_h265.c`, `cedrus_mpeg2.c`, and `cedrus_vp8.c`.

## Risks
The control pointer array allocation uses `sizeof(ctrl) * CEDRUS_CONTROLS_COUNT + 1`, which allocates one extra byte rather than one extra pointer; this relies on zeroed allocation and may be a latent terminator-size bug. HEVC bit-depth changes are forbidden after capture buffers are busy, so format/control ordering is user-visible. Capability masks in variants must match hardware support exactly or unsupported controls/formats may be exposed.

## Test/Build Signals
Build validates all V4L2/media/mem2mem symbols and codec externs. Runtime signals include `/dev/video*` registration, media request validation failures for missing/multiple buffers, SPS validation errors for unsupported chroma/bit depth, and per-compatible format/control enumeration.
