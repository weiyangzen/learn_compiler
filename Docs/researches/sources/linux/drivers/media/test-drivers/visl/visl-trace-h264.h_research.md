# Research: sources/linux/drivers/media/test-drivers/visl/visl-trace-h264.h

## Purpose
`visl-trace-h264.h` defines trace events for H.264 stateless decode controls used by VISL. It exposes SPS, PPS, scaling matrix, prediction weights, slice parameters, reference lists, decode parameters, and DPB entries to kernel tracing.

## Important APIs/Data Structures
The header sets `TRACE_SYSTEM` to `visl_h264_controls`. Event classes copy whole V4L2 structures such as `v4l2_ctrl_h264_sps`, `v4l2_ctrl_h264_pps`, `v4l2_ctrl_h264_scaling_matrix`, `v4l2_ctrl_h264_pred_weights`, `v4l2_ctrl_h264_slice_params`, `v4l2_ctrl_h264_decode_params`, `v4l2_h264_reference`, and `v4l2_h264_dpb_entry`.

Concrete events include `v4l2_ctrl_h264_sps`, `v4l2_ctrl_h264_pps`, `v4l2_ctrl_h264_scaling_matrix`, `v4l2_ctrl_h264_pred_weights`, `v4l2_ctrl_h264_slice_params`, `v4l2_h264_ref_pic_list0`, `v4l2_h264_ref_pic_list1`, `v4l2_ctrl_h264_decode_params`, and `v4l2_h264_dpb_entry`.

## Control Flow
`visl_trace_ctrls()` emits the control-level tracepoints once per H.264 run, then iterates through reference picture lists and DPB entries to emit per-entry events with an index. The trace subsystem formats the copied control data when events are consumed.

## Dependencies
This header depends on V4L2 H.264 stateless control definitions and Linux tracepoint macros. It is instantiated by `visl-trace-points.c`.

## Integration Points
`visl-dec.c` includes and calls the generated H.264 trace wrappers. The trace events complement the TPG text drawn into output frames by exposing the full submitted control payload to tracing tools.

## Risks
The tracepoints are tightly coupled to the exact shape of H.264 control structs and arrays. Verbose array and DPB tracing can be expensive when enabled. The second loop in `visl-dec.c` uses the list0 array size when iterating list1; if the arrays ever diverge, tracing would become incomplete or unsafe.

## Test/Build Signals
Build signals include tracepoint compilation against current H.264 V4L2 control structures. Runtime signals include events under `visl_h264_controls` for each H.264 VISL frame, with reference-list and DPB entry counts matching the control array sizes.
