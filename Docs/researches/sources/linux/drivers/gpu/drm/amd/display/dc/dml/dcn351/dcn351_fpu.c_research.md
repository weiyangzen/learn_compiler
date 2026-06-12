# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml/dcn351/dcn351_fpu.c

## Purpose
This file provides DCN3.51 FPU-side DML support. It mirrors much of DCN3.5 behavior but uses DCN3.51-specific IP/SOC defaults, clock limits, latency values, and a z-state policy that excludes z9/z10 support.

## Important APIs/data structures
Exports are `dcn351_update_bw_bounding_box_fpu`, `dcn351_populate_dml_pipes_from_context_fpu`, and `dcn351_decide_zstate_support`. Global mutable defaults are `dcn3_51_ip` and `dcn3_51_soc`, with eight default voltage states that include DCFCLK, fabric, SOCCLK, DRAM speed, DISPCLK, DPPCLK, PHY, DSC, and DTB clock values.

Private helpers are `is_dual_plane`, `micro_sec_to_vert_lines`, and `get_vertical_back_porch`. Runtime state flows through `clk_bw_params`, `dc->scratch.update_bw_bounding_box.clock_limits`, `display_e2e_pipe_params_st`, `pipe_ctx`, stream timing, and `dc->dml2_options.bbox_overrides`.

## Control flow
`dcn351_update_bw_bounding_box_fpu` updates max OTG/DPP and channel count, validates the PMFW clock table, finds max dispclk/dppclk, maps each clock-table entry to the closest default DCN3.51 voltage level, fills a scratch clock limit table, copies it into `dcn3_51_soc`, applies debug and `bb_overrides` latency changes, initializes DML with `DML_PROJECT_DCN31`, and mirrors clock/latency data into DML2 overrides when the clock table has more than two entries.

`dcn351_populate_dml_pipes_from_context_fpu` delegates base population to DCN31, then adjusts each active pipe's nominal vblank, immediate-flip requirement, unbounded request mode, DCC fraction, vfront porch, DCC rate, DSC input bpc, and GPUVM page size. It sets DET buffer size to 384 KiB by default, lowers it to 192 KiB and enables unbounded requests for eligible single-plane single-stream cases, honors debug CRB policy, and handles eDP seamless boot ODM policy.

`dcn351_decide_zstate_support` counts planes and allows only z8-oriented support: empty/no-plane contexts allow `ALLOW_Z8_ONLY`; single eDP PSR/replay on pwrseq0 may allow z8 if the DML stutter period exceeds the configured threshold. It writes the decision to `context->bw_ctx.bw.dcn.clk.zstate_support`.

## Dependencies
The file includes DCN31/DCN32/DCN35/DCN351 resource headers, `dml/dcn31/dcn31_fpu.h`, `dml/dcn35/dcn35_fpu.h`, `dml/dml_inline_defs.h`, and `link_service.h`. It depends on DCN31 pipe population helpers, DML initialization, FPU assertion helpers, PSR/replay link data, and common display timing structures.

## Integration points
DCN351 resource code calls these functions during bounding-box setup, validation pipe preparation, and z-state policy calculation. The file deliberately initializes legacy DML as `DML_PROJECT_DCN31`, indicating DCN351 reuses the DCN31 DML calculation path with updated bounding boxes and pipe adjustments.

## Risks
The z-state function assigns `support = allow_z8 ? allow_z8 : DCN_ZSTATE_SUPPORT_DISALLOW`, which stores a boolean value into an enum and may rely on enum values matching truthiness; this is riskier than assigning `DCN_ZSTATE_SUPPORT_ALLOW_Z8_ONLY` explicitly. Like DCN35, pipe ordering assumes active pipes in the resource context align with DML pipe indices after the delegated base population. Mutable global bounding boxes and repeated override application can make call ordering important.

## Test/build signals
Compilation checks DCN351 resource/DML fields. Runtime signals include mode validation on DCN351 clock tables, DML2 override creation, DSC input bpc handling, DET buffer and unbounded request behavior, eDP seamless boot ODM policy, and z-state behavior for idle, PSR, replay, and non-eDP cases.
