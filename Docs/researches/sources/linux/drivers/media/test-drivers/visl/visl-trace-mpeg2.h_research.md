# Research: sources/linux/drivers/media/test-drivers/visl/visl-trace-mpeg2.h

## Purpose
`visl-trace-mpeg2.h` defines trace events for MPEG-2 stateless controls submitted to VISL.

## Important APIs/Data Structures
The header sets `TRACE_SYSTEM` to `visl_mpeg2_controls` and declares event classes for `v4l2_ctrl_mpeg2_sequence`, `v4l2_ctrl_mpeg2_picture`, and `v4l2_ctrl_mpeg2_quantisation`. Concrete events are `v4l2_ctrl_mpeg2_sequence`, `v4l2_ctrl_mpeg2_picture`, and `v4l2_ctrl_mpeg2_quantisation`.

The trace output includes sequence dimensions and profile/level data, picture reference timestamps and coding metadata, and quantisation matrices.

## Control Flow
When `visl_trace_ctrls()` handles `VISL_CODEC_MPEG2`, it calls the generated trace wrappers for sequence, picture, and quantisation controls. Each tracepoint copies the current control struct and formats it for trace readers.

## Dependencies
This file depends on Linux tracepoint macros and MPEG-2 stateless V4L2 control definitions. Tracepoint instantiation is provided by `visl-trace-points.c`.

## Integration Points
`visl-dec.c` includes this header and emits the generated events during MPEG-2 virtual decode runs. The events share the same trace include path pattern as the other VISL codec trace headers.

## Risks
Quantisation matrix formatting can be verbose. The event definitions must track any field changes in MPEG-2 V4L2 controls. The decoder caller must ensure the three MPEG-2 control pointers are valid before tracing.

## Test/Build Signals
Build signals include successful tracepoint generation and valid references to MPEG-2 V4L2 control fields. Runtime signals include `visl_mpeg2_controls` events for MPEG-2 requests submitted to VISL.
