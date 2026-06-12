# Research: sources/linux/drivers/media/test-drivers/visl/visl-trace-vp9.h

## Purpose
`visl-trace-vp9.h` defines trace events for VP9 stateless frame and compressed-header controls used by VISL.

## Important APIs/Data Structures
The header sets `TRACE_SYSTEM` to `visl_vp9_controls`. It declares event classes for `v4l2_ctrl_vp9_frame`, `v4l2_ctrl_vp9_compressed_hdr`, compressed coefficient probabilities within that header, and `v4l2_vp9_mv_probs`. Concrete events include `v4l2_ctrl_vp9_frame`, `v4l2_ctrl_vp9_compressed_hdr`, `v4l2_ctrl_vp9_compressed_coeff`, and `v4l2_vp9_mv_probs`.

The trace output includes loop filter deltas, quantization, segmentation, tile fields, reference timestamps, interpolation/filter settings, coefficient probabilities, and motion-vector probabilities.

## Control Flow
When VISL runs VP9, `visl_trace_ctrls()` emits frame, compressed header, compressed coefficient, and motion-vector probability events. Some events use the same compressed-header control but format different nested data.

## Dependencies
This header depends on Linux tracepoint infrastructure and VP9 stateless V4L2 controls. Trace definitions are generated through the VISL tracepoint source file.

## Integration Points
`visl-dec.c` includes the header and calls the generated wrappers. It integrates with the VP9 control descriptors registered in `visl-core.c` and the VP9 coded format declared in `visl-video.c`.

## Risks
VP9 compressed-header arrays are large and trace output can be expensive. Field and array assumptions must be kept in sync with the V4L2 VP9 API. A missing compressed-header control would make the VP9 trace path unsafe.

## Test/Build Signals
Build signals include successful tracepoint compilation against VP9 control definitions. Runtime signals include events under `visl_vp9_controls` when VP9 stateless requests are processed by VISL.
