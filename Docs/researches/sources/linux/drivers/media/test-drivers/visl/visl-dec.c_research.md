# Research: sources/linux/drivers/media/test-drivers/visl/visl-dec.c

## Purpose
`visl-dec.c` implements VISL's virtual decode run. It does not decode compressed video; instead it applies request controls, gathers codec-specific metadata, renders diagnostic text into the CAPTURE buffer using the V4L2 test pattern generator, emits tracepoints for submitted controls, optionally dumps raw OUTPUT bitstreams to debugfs, and completes the mem2mem job.

## Important APIs/Data Structures
`struct visl_run` carries the source and destination vb2 buffers plus a codec-specific union of control pointers. `plane_vaddr()` handles single-buffer multiplanar addressing for TPG writes. `visl_get_ref_frames()` formats reference timestamp and vb2-index information for FWHT, MPEG-2, VP8, VP9, H.264, HEVC, and AV1. `visl_tpg_fill()` writes frame metadata, codec-specific values, reference lists, format details, and optional queue status into the output image. `visl_trace_ctrls()` calls tracepoint wrappers from the VISL trace headers.

The exported runtime entry point is `visl_device_run()`, used as the mem2mem `device_run` callback.

## Control Flow
`visl_device_run()` fetches the next source and destination buffers, applies source request controls if a request is present, copies metadata from source to destination, increments per-queue sequence counters, and sets the destination field. It then switches on `ctx->current_codec` and populates the codec-specific control pointers from the context's control handler.

After logging selected frame data, it calls `visl_tpg_fill()` to draw diagnostics into the destination buffer, calls `visl_trace_ctrls()` to emit trace events, optionally calls `visl_trace_bitstream()` for configured frame ranges, completes request controls, simulates processing latency with `usleep_range()` if configured, and finishes the mem2mem job with `VB2_BUF_STATE_DONE`.

## Dependencies
The file depends on V4L2 mem2mem, videobuf2, V4L2 stateless control definitions, the V4L2 test pattern generator, kernel timing/sleep APIs, debugfs hooks, and all VISL trace headers. It relies on `visl_find_control_data()` from `visl-core.c` and format/queue state initialized by `visl-video.c`.

## Integration Points
`visl-core.c` installs `visl_device_run()` into `v4l2_m2m_ops`. `visl-video.c` initializes queue state and sets `ctx->current_codec`. `visl-debugfs.c` receives bitstream trace requests. Tracepoint headers describe the control payloads that this file emits for ftrace/perf-style consumers.

## Risks
Most codec-specific paths assume the relevant stateless controls are present and populated; missing or mismatched control state can lead to invalid pointer dereferences. The TPG string buffer is reused heavily and must remain large enough for verbose queue diagnostics. AV1 reference index handling trusts `ref_frame_idx` values from controls. Artificial processing delay can affect test timing.

## Test/Build Signals
Runtime signals include dequeued CAPTURE buffers containing human-readable VISL frame metadata, sequence counters increasing on both queues, ftrace events for selected controls, request controls completing, and optional debugfs bitstream blobs. Build signals include successful inclusion of all `visl-trace-*.h` headers and V4L2 stateless control structure definitions.
