# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml/dcn35/dcn35_fpu.c

## Purpose
This file provides DCN3.5 FPU-side DML support: IP/SOC bounding-box defaults, runtime bounding-box updates, DML pipe population adjustments, and z-state policy decisions. It adapts DCN31 DML paths to DCN3.5 hardware characteristics while feeding DML2 overrides.

## Important APIs/data structures
Exports are `dcn35_build_wm_range_table_fpu`, `dcn35_update_bw_bounding_box_fpu`, `dcn35_populate_dml_pipes_from_context_fpu`, and `dcn35_decide_zstate_support`. Global mutable defaults are `dcn3_5_ip` and `dcn3_5_soc`.

Important helper logic includes `is_dual_plane`, `micro_sec_to_vert_lines`, and `get_vertical_back_porch`. The update function uses `struct clk_bw_params`, `struct clk_limit_table`, `dc->scratch.update_bw_bounding_box.clock_limits`, and DML2 bbox override tables. Pipe population uses `display_e2e_pipe_params_st`, `resource_context`, `pipe_ctx`, and stream timing fields.

## Control flow
`dcn35_update_bw_bounding_box_fpu` asserts FPU availability, updates max OTG/DPP and channel count from the resource pool and bandwidth params, scans the PMFW clock table for maximum dispclk/dppclk, maps each PMFW entry to the closest default voltage state, fills derived clock limits, copies them into `dcn3_5_soc`, applies latency overrides, initializes DML as `DML_PROJECT_DCN31`, and mirrors clock/latency data into DML2 overrides when enough entries exist.

`dcn35_populate_dml_pipes_from_context_fpu` first delegates base pipe population to `dcn31_populate_dml_pipes_from_context`, then iterates active pipes to adjust vblank nominal lines, force immediate flip, disable unbounded requests by default, zero DCC fractions, set vfront porch, DCC rate, DSC input bpc, and GPUVM page size. It then chooses DET buffer size based on single-plane single-stream Z9 MPC eligibility, debug CRB policy, or multi-stream upscaling, and may force ODM combine policy for eDP seamless boot optimization.

`dcn35_decide_zstate_support` counts planes and then allows/disallows z-states based on stream count, eDP, PSR/replay status, pwrseq link index, and DML stutter period versus debug residency thresholds.

## Dependencies
The file includes resource headers for DCN31/DCN32/DCN35, `dml/dcn31/dcn31_fpu.h`, `dml/dml_inline_defs.h`, and `link_service.h`. It depends on `dml_init_instance`, `dcn31_populate_dml_pipes_from_context`, `dcn31_zero_pipe_dcc_fraction`, kernel-style `min`/`max`, `ASSERT`, `dc_assert_fp_enabled`, and display link PSR/replay structures.

## Integration points
DCN35 resource code calls these functions to update bandwidth models, populate DML pipes before validation, and decide SMU z-state support after DML computes stutter period. The file updates both DML1 state and `dc->dml2_options.bbox_overrides`, so it is part of the transition between legacy DML and DML2.

## Risks
`dcn35_build_wm_range_table_fpu` is a TODO stub, so callers should not expect it to configure watermark ranges. The bounding-box globals are mutable and can persist override state across calls. Pipe population assumes the base DCN31 population order matches the active pipe iteration order. There is a potential null-risk if `pipe_cnt == 1` but the retained `pipe` does not have the expected plane/stream relation; the code guards most uses but relies on prior iteration state. DSC input bpc defaults assert for unknown color depths.

## Test/build signals
Compilation validates resource/DML field compatibility. Runtime signals include successful FPU assertions, correct DML initialization, mode validation under varied PMFW clock tables, DSC mode coverage, immediate-flip underflow avoidance, DET sizing decisions, eDP seamless boot ODM behavior, and z-state logs through `DC_LOG_SMU`.
