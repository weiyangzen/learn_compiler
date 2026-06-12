# Research: sources/linux/drivers/media/platform/qcom/camss/camss-video.h

## Purpose

This header defines the CAMSS capture video-node abstraction shared between VFE code and the V4L2/vb2 implementation.

## Important APIs/Data Structures

- `struct camss_buffer` wraps a `vb2_v4l2_buffer`, up to three DMA addresses, and a list node for hardware pending queues.
- `struct camss_video_ops` is the hardware-facing queue/flush contract used by `camss-video.c`.
- `struct camss_video` owns the vb2 queue, V4L2 video device, media pad, current active format, media pipeline object, queue and device locks, format metadata, bytes-per-line alignment, and line-based flag.
- `msm_video_register()` and `msm_video_unregister()` are the public lifecycle APIs for creating and destroying capture video nodes.

## Control Flow

The VFE registration path fills `struct camss_video` fields such as type, CAMSS pointer, ops, alignment, line-based mode, and format table, then calls `msm_video_register()`. Once registered, vb2 queue callbacks use `camss_video_ops` to hand buffers to the owning VFE output path and to flush them during errors or stop.

## Dependencies

The header depends on Linux mutexes, V4L2 device/file-handle/media-bus types, media entities, and videobuf2 V4L2 types. It forward-declares `struct camss` indirectly through pointer use in `struct camss_video`.

## Integration Points

`camss-vfe.c` embeds `struct camss_video` in each `struct vfe_line` and calls the register/unregister functions. Generation-specific VFE files supply queue/flush behavior through `struct camss_video_ops`. Userspace interacts with the resulting `video_device` through standard V4L2 capture ioctls.

## Risks

The buffer abstraction assumes no more than three DMA planes. The video object stores both media graph state and vb2 queue state, so locking must be consistent between V4L2 file operations, queue callbacks, and hardware buffer completion. Callers must initialize `formats`, `nformats`, `camss`, `type`, and `ops` before registration.

## Test/Build Signals

Compile coverage is provided by VFE and video implementation files. Runtime validation includes successful video device registration, vb2 queue initialization, stable buffer queueing through the ops table, and clean unregister behavior without CAMSS refcount leaks.
