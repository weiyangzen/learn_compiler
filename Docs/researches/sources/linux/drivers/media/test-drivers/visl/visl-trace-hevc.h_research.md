# Research: sources/linux/drivers/media/test-drivers/visl/visl-trace-hevc.h

## Purpose
`visl-trace-hevc.h` defines trace events for HEVC stateless decode controls. It lets VISL users inspect HEVC SPS, PPS, slice parameters, prediction weights, scaling matrix, decode parameters, extended RPS controls, and DPB entries through kernel tracing.

## Important APIs/Data Structures
The header sets `TRACE_SYSTEM` to `visl_hevc_controls`. It declares event classes for V4L2 HEVC control structs including `v4l2_ctrl_hevc_sps`, `v4l2_ctrl_hevc_pps`, `v4l2_ctrl_hevc_slice_params`, `v4l2_hevc_pred_weight_table`, `v4l2_ctrl_hevc_scaling_matrix`, `v4l2_ctrl_hevc_decode_params`, `v4l2_ctrl_hevc_ext_sps_lt_rps`, `v4l2_ctrl_hevc_ext_sps_st_rps`, and `v4l2_hevc_dpb_entry`.

Concrete events are defined for each event class, including `v4l2_ctrl_hevc_sps`, `v4l2_ctrl_hevc_pps`, `v4l2_ctrl_hevc_slice_params`, `v4l2_hevc_pred_weight_table`, `v4l2_ctrl_hevc_scaling_matrix`, `v4l2_ctrl_hevc_decode_params`, `v4l2_ctrl_hevc_ext_sps_lt_rps`, `v4l2_ctrl_hevc_ext_sps_st_rps`, and `v4l2_hevc_dpb_entry`.

## Control Flow
During a HEVC VISL run, `visl_trace_ctrls()` calls generated trace wrappers for the current HEVC controls and iterates over DPB entries. Each event copies the control payload into a trace record and formats selected scalar, flag, and array fields.

## Dependencies
The header depends on Linux tracepoint infrastructure and HEVC stateless V4L2 control structs. It relies on `visl-trace-points.c` for `CREATE_TRACE_POINTS`.

## Integration Points
`visl-dec.c` includes this header and invokes the generated trace functions. The trace data integrates with VISL's generated-frame diagnostics by exposing more complete HEVC control state.

## Risks
HEVC controls are large and structurally complex; format strings can become stale as controls evolve. Trace overhead can be significant when dumping matrices, RPS data, and DPB information. Null or missing optional controls in the run data would be unsafe because trace wrappers expect valid pointers.

## Test/Build Signals
Build signals include successful tracepoint generation against current HEVC V4L2 structures. Runtime signals include `visl_hevc_controls` events during HEVC frame submission, especially one DPB event per decode-parameter DPB entry.
