# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml/dcn31/dcn31_fpu.h

## Purpose
This header declares the public DCN 3.1-family FPU helper API and common DET/compbuf sizing constants. It covers DCN 3.1, 3.15, and 3.16 bandwidth-bounding-box and watermark/DLG helper entry points.

## Important APIs/Data Structures
- Constants: `DCN3_1_DEFAULT_DET_SIZE`, `DCN3_15_DEFAULT_DET_SIZE`, `DCN3_15_MIN_COMPBUF_SIZE_KB`, `DCN3_16_DEFAULT_DET_SIZE`, and `DCN3_16_MIN_COMPBUF_SIZE_KB`.
- DCC and watermark helpers: `dcn31_zero_pipe_dcc_fraction()`, `dcn31_update_soc_for_wm_a()`, and `dcn315_update_soc_for_wm_a()`.
- Main calculation helper: `dcn31_calculate_wm_and_dlg_fp()`.
- Bounding-box update helpers: `dcn31_update_bw_bounding_box_fpu()`, `dcn315_update_bw_bounding_box_fpu()`, and `dcn316_update_bw_bounding_box_fpu()`.
- Numeric helpers: `dcn_get_max_non_odm_pix_rate_100hz()` and `dcn_get_approx_det_segs_required_for_pstate()`.
- Pipe population declaration: `dcn31x_populate_dml_pipes_from_context()`.

## Control Flow
The header has no executable control flow. It exposes a set of FPU-sensitive helper functions to resource code and declares the constants used by DCN 3.1-family IP table initialization.

## Dependencies
- Relies on caller include context for `display_e2e_pipe_params_st`, `struct dc`, `struct dc_state`, `struct clk_bw_params`, `struct _vcs_dpi_soc_bounding_box_st`, and `enum dc_validate_mode`.
- The implementations in the listed `dcn31_fpu.c` file assert active FPU access.

## Integration Points
- Included by DCN 3.1, 3.15, and 3.16 resource code to access variant-specific DML setup and watermark calculations.
- The DET and compbuf constants are shared with IP table setup and resource sizing policy.
- The declaration for `dcn31x_populate_dml_pipes_from_context()` is part of this public contract, but that function is not defined in the listed `dcn31_fpu.c` snapshot; it must be provided by another compiled source or the build will fail.

## Risks
- As with neighboring FPU headers, the FPU precondition is not encoded in the type system.
- The header does not include its referenced types directly, so include-order regressions can surface as compile errors.
- The exposed API mixes variant-specific and generic helpers; callers must choose the correct DCN 3.1-family variant.
- The declared but not locally implemented `dcn31x_populate_dml_pipes_from_context()` is an integration risk when auditing only this file subset.

## Test/Build Signals
- Compile validation should ensure every referenced type is visible at include sites.
- Link validation must confirm that all declared functions, including `dcn31x_populate_dml_pipes_from_context()`, are defined in the final build.
- Runtime coverage should call each variant bounding-box update under an FPU-safe wrapper and validate DET/compbuf sizing constants through representative pipe configurations.
