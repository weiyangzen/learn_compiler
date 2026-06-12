# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml2_0/dml2_utils.c

## Purpose
This file provides DML2.0 utility functions for copying DML array entries, mapping DML results back to DC clock/watermark/resource state, calculating RQ/DLG parameters, and enforcing DET buffer allocation policy.

## Important APIs and data structures
- Copy helpers: `dml2_util_copy_dml_timing()`, `dml2_util_copy_dml_plane()`, `dml2_util_copy_dml_surface()`, and `dml2_util_copy_dml_output()`.
- Clock/link helpers: `dml2_util_get_maximum_odm_combine_for_output()`, `is_dp2p0_output_encoder()`, `is_dtbclk_required()`, and `dml2_copy_clocks_to_dc_state()`.
- Mapping helpers: `dml2_helper_find_dml_pipe_idx_by_stream_id()` and internal plane-ID lookup.
- Programming helpers: `dml2_calculate_rq_and_dlg_params()`, `dml2_extract_watermark_set()`, `dml2_extract_writeback_wm()`, `dml2_apply_det_buffer_allocation_policy()`, and `dml2_verify_det_buffer_configuration()`.
- State includes `struct dml2_context`, `struct dc_state`, `struct pipe_ctx`, `struct display_mode_lib_st`, DML register structs, and `struct dml2_helper_det_policy_scratch`.

## Control flow
The main resource-programming flow iterates DC pipes, resolves each pipe to a DML pipe index through plane or stream mapping, populates DLG timing parameters, handles phantom-pipe DET/unbounded-request overrides, reads DPPCLK/DET/MALL sizes from DML getters, extracts RQ/DLG/TTU registers, and updates DC bandwidth clocks. Watermark extraction copies DML getter values into DC watermark sets, while writeback extraction fills MCIF writeback arbitration fields when streams have writeback enabled.

DET allocation first initializes scratch DPP-per-surface counts to one. The policy divides total DET capacity across streams, planes, and DPPs, aligns overrides to segment size, and later verifies whether programmed DET usage exceeds maximum capacity. Verification stores DPP-per-surface output for a possible recalculation pass.

## Dependencies
The file includes `display_mode_core.h`, `dml_display_rq_dlg_calc.h`, `dml2_internal_types.h`, `dml2_translation_helper.h`, and `dml2_utils.h`. It depends on DML getters, DC signal helpers, SubVP classification helpers, and RQ/DLG extraction functions.

## Integration points
`dml2_wrapper_fpu.c` calls DET initialization, DET policy application, DET verification, clock copying, watermark extraction, and RQ/DLG calculation during full validation. `dml2_mall_phantom.c` uses the stream-ID mapping helper to locate DML SubVP data.

## Risks
- Mapping failures use `0xFFFFFFFF`/negative sentinel values across unsigned variables, so signedness must remain intentional.
- `dml2_extract_writeback_wm()` indexes `context->res_ctx.pipe_ctx[i].stream` while iterating DMB entries, which relies on valid stream pointers for relevant indices.
- DET rounding masks with `~0x3F`, implicitly assuming 64 KB segment alignment.
- Phantom-pipe handling must match translation and SubVP classification or DET and MALL sizes will be wrong.

## Test/build signals
Build success validates the DML getter/register API shape. Runtime signals include populated `pipe_ctx` RQ/DLG/TTU registers, sensible DPPCLK and watermark values, no DET recalculation assertion after the second pass, and correct DTBCLK enablement for DP2/HPO outputs.
