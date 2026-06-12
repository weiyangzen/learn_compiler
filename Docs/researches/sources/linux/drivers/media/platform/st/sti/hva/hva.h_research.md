# Research: sources/linux/drivers/media/platform/st/sti/hva/hva.h

## Purpose
This header defines the shared HVA driver model used by the V4L2 frontend, hardware layer, debugfs code, and encoder backends. It centralizes device/context structures, frame and stream buffer representations, H.264 controls, encoder operations, limits, flags, and debug declarations.

## Important APIs and Data Structures
- `struct hva_frameinfo` describes uncompressed input frames: fourcc, visible dimensions, aligned dimensions, and buffer size.
- `struct hva_streaminfo` describes compressed output streams: fourcc, dimensions, and textual H.264 profile/level labels.
- `struct hva_controls` mirrors V4L2 MPEG/H.264 controls used by encoder backends.
- `struct hva_frame` and `struct hva_stream` wrap `vb2_v4l2_buffer` for OUTPUT and CAPTURE queues and cache DMA/virtual addresses plus prepared state.
- `struct hva_ctx` is a per-open encoder instance with V4L2 file handle, control handler, selected encoder, queue/run state, format/colorimetry state, counters, and optional debug data.
- `struct hva_dev` is the device-wide object with V4L2 device/video node, mem2mem device, hardware resources, encoder registry, instance slots, register snapshots, and optional debug data.
- `struct hva_enc` is the codec backend contract: `open`, `close`, and `encode` for one pixel-format to stream-format pair.

## Control Flow
At probe time the V4L2 frontend populates `struct hva_dev`, registers available `struct hva_enc` implementations, and exposes supported raw and stream formats. On file open, `struct hva_ctx` is allocated and initialized with defaults, controls, and mem2mem queues. Buffers are cast back to `struct hva_frame` or `struct hva_stream` through `to_hva_frame()` and `to_hva_stream()`. During streaming, the selected `struct hva_enc` stores private data in `ctx->priv`, consumes `ctx->frameinfo`, `ctx->streaminfo`, and `ctx->ctrls`, and updates stream payload information.

## Dependencies
The header depends on V4L2 controls, V4L2 devices, vb2 V4L2 buffers, and V4L2 mem2mem. Debugfs-related structures and functions are guarded by `CONFIG_VIDEO_STI_HVA_DEBUGFS`. Encoder symbols `nv12h264enc` and `nv21h264enc` must be provided by local encoder implementation files.

## Integration Points
`hva-v4l2.c` uses almost every structure in this header. Hardware support code consumes `hva_dev` resources such as registers, clocks, IRQs, completions, and mutexes. Encoder implementations use `hva_ctx`, `hva_frame`, `hva_stream`, and `hva_controls` through the `hva_enc` callback contract. Debugfs code attaches to the optional `dbg` fields and exported debug helper prototypes.

## Risks
The header encodes fixed limits such as `HVA_MAX_INSTANCES`, `HVA_MAX_ENCODERS`, and `HVA_MAX_FORMATS`; frontend code must preserve bounds when registering encoders and instances. `HVA_MAX_FORMATS` equals `HVA_MAX_ENCODERS`, which assumes at most one unique pixel/stream format per encoder registration slot. Buffer wrappers cache DMA addresses after first prepare, so queue lifetime and format changes must prevent stale metadata. `profile` and `level` are fixed 32-byte strings and require bounded writes.

## Test and Build Signals
Successful compilation verifies that all users agree on structure layout and callback prototypes. Runtime signals include correct buffer casting in vb2 queues, encoder callbacks receiving initialized `ctx->priv` and format fields, debugfs builds resolving the optional declarations, and the V4L2 frontend enforcing instance/encoder limits without overruns.
