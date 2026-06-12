# Research: sources/linux/drivers/media/test-drivers/visl/visl-trace-av1.h

## Purpose
`visl-trace-av1.h` defines ftrace trace events for AV1 stateless decoder controls submitted to VISL. It makes AV1 sequence, frame, tile group entry, and film grain control contents visible through kernel tracing.

## Important APIs/Data Structures
The header sets `TRACE_SYSTEM` to `visl_av1_controls` and declares event classes for `struct v4l2_ctrl_av1_sequence`, `struct v4l2_ctrl_av1_tile_group_entry`, `struct v4l2_ctrl_av1_frame`, and `struct v4l2_ctrl_av1_film_grain`. It uses `__field_struct()` to copy whole V4L2 control payloads into trace entries and `TP_printk()` to render flags, dimensions, order hints, tile info, segmentation, loop filter, CDEF, global motion, film grain, and reference metadata.

Defined events include `v4l2_ctrl_av1_sequence`, `v4l2_ctrl_av1_frame`, `v4l2_ctrl_av1_tile_group_entry`, and `v4l2_ctrl_av1_film_grain`.

## Control Flow
When `visl_trace_ctrls()` handles `VISL_CODEC_AV1`, it invokes the trace wrappers generated from this header. The trace event copies the current control payload and formats it when read from the tracing subsystem.

## Dependencies
This file depends on Linux tracepoint macros, V4L2 AV1 stateless control structs, and the trace include path convention at the bottom of the file. It is materialized by `visl-trace-points.c` through `CREATE_TRACE_POINTS`.

## Integration Points
`visl-dec.c` includes this header and calls the generated `trace_v4l2_ctrl_av1_*()` functions. The generated tracepoints integrate with ftrace/perf tooling and with the rest of the VISL codec tracing suite.

## Risks
Trace format strings must stay synchronized with V4L2 AV1 control layouts. Large copied structs and verbose array formatting can add overhead when tracing is enabled. If new AV1 control fields are added upstream, this trace may become incomplete until updated.

## Test/Build Signals
Build signals include successful tracepoint generation from `visl-trace-points.c` and no format/type mismatches against AV1 V4L2 structs. Runtime signals include events under the `visl_av1_controls` trace system when AV1 frames are submitted to VISL.
