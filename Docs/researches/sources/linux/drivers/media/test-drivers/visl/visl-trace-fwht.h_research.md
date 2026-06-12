# Research: sources/linux/drivers/media/test-drivers/visl/visl-trace-fwht.h

## Purpose
`visl-trace-fwht.h` defines the trace event used to dump FWHT stateless control parameters submitted to VISL.

## Important APIs/Data Structures
The header sets `TRACE_SYSTEM` to `visl_fwht_controls` and declares an event class for `struct v4l2_ctrl_fwht_params`. The trace entry records backward reference timestamp, version, dimensions, flags, colorspace, transfer function, YCbCr encoding, and quantization. It defines the concrete event `v4l2_ctrl_fwht_params`.

## Control Flow
`visl_trace_ctrls()` calls `trace_v4l2_ctrl_fwht_params()` when the active codec is FWHT. The tracepoint copies selected fields from the FWHT control and renders them through the tracing subsystem.

## Dependencies
The file depends on Linux tracepoint infrastructure and V4L2 FWHT stateless control definitions. `TRACE_INCLUDE_PATH` and `TRACE_INCLUDE_FILE` route trace generation to this header.

## Integration Points
`visl-dec.c` includes this header for the generated trace wrapper, and `visl-trace-points.c` instantiates the tracepoint definitions.

## Risks
The event records a fixed subset of FWHT control fields. Any future FWHT control layout changes need matching trace updates. Trace flag formatting depends on the V4L2 flag names remaining valid.

## Test/Build Signals
Build signals include successful trace header generation and no FWHT struct field mismatches. Runtime signals include `visl_fwht_controls:v4l2_ctrl_fwht_params` events during FWHT VISL runs.
