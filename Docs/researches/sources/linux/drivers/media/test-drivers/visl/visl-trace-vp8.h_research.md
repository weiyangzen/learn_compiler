# Research: sources/linux/drivers/media/test-drivers/visl/visl-trace-vp8.h

## Purpose
`visl-trace-vp8.h` defines trace events for VP8 stateless frame controls submitted to VISL.

## Important APIs/Data Structures
The header sets `TRACE_SYSTEM` to `visl_vp8_controls`. It declares one event class focused on VP8 entropy probabilities and another for the broader `v4l2_ctrl_vp8_frame` payload. Concrete events are `v4l2_ctrl_vp8_frame` and `v4l2_ctrl_vp8_entropy`.

Trace output covers segmentation, loop filter, quantization, entropy, reference timestamps, dimensions, probabilities, and frame flags.

## Control Flow
During VP8 VISL runs, `visl_trace_ctrls()` calls `trace_v4l2_ctrl_vp8_frame()` and `trace_v4l2_ctrl_vp8_entropy()` using the same submitted frame control. The trace subsystem copies and formats the control payload.

## Dependencies
This file depends on Linux tracepoint macros and `struct v4l2_ctrl_vp8_frame`. It is instantiated by the VISL tracepoint compilation unit.

## Integration Points
`visl-dec.c` includes this header and invokes generated VP8 trace wrappers. It complements `visl_tpg_fill()` reference timestamp rendering for VP8 by dumping deeper control state.

## Risks
Probability array formatting is verbose and tied to fixed VP8 control dimensions. Changes in the V4L2 VP8 control layout require trace updates. Trace calls assume the VP8 frame control pointer is valid.

## Test/Build Signals
Build signals include successful trace generation against the VP8 control struct. Runtime signals include `visl_vp8_controls:v4l2_ctrl_vp8_frame` and `v4l2_ctrl_vp8_entropy` events for VP8 frames.
