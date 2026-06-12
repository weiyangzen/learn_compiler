# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml/dcn30/dcn30_fpu.c

## Purpose
This file contains floating-point DCN 3.0 display bandwidth support: the default DCN 3.0 IP and SoC bounding boxes, writeback modeling for DML pipes, watermark calculation, DLG programming coordination, dummy p-state and firmware MCLK switching support, clock/bounding-box updates, watermark range table construction, and BIOS-derived SoC latency patching.

## Important APIs/Data Structures
- Global bounding boxes are `dcn3_0_ip` and `dcn3_0_soc`, initialized with DCN 3.0 hardware limits, buffer sizes, clock defaults, latency defaults, scaling limits, writeback limits, VM settings, and bandwidth percentages.
- Public functions include `dcn30_fpu_populate_dml_writeback_from_context()`, `dcn30_fpu_set_mcif_arb_params()`, `dcn30_fpu_update_soc_for_wm_a()`, `dcn30_fpu_calculate_wm_and_dlg()`, clock/bounding-box update helpers, dummy latency search, watermark table construction, and SoC patching.
- Main external structures are `struct dc`, `struct dc_state`, `struct resource_context`, `display_e2e_pipe_params_st`, `struct clk_mgr`, `struct clk_bw_params`, `struct dc_bounding_box_max_clk`, `struct mcif_arb_params`, and BIOS `bp_soc_bb_info`.
- Watermark sets are represented through `WM_A`, `WM_B`, `WM_C`, and `WM_D` entries in `bw_params->wm_table`.

## Control Flow
- Writeback population walks active pipes and each stream's writeback entries, matches enabled writebacks to the pipe plane, derives crop/source/destination dimensions and scaling taps, computes writeback DISPCLK, and stores the worst-case writeback parameters into the DML pipe.
- MCIF arbitration setup fills every CLI and p-state watermark slot from DML writeback watermark helpers and derives DRAM speed change duration from the DML VBA writeback end position and refclk.
- Watermark A update copies firmware or table-provided p-state and self-refresh latencies into the current DML SoC state, with special handling for firmware-based MCLK switching.
- `dcn30_fpu_calculate_wm_and_dlg()` is the main flow: reset FPO state, detect p-state support, optionally test firmware-based vblank stretch with dummy latency, set DCFCLK/SOCCLK, calculate watermark sets B and C, calculate or substitute set A, mirror set D from A, set per-pipe DISPCLK/DPPCLK, apply forced/debug clock overrides, apply an FPO DRAM-speed workaround, call `dcn20_calculate_dlg_params()`, restore latency when needed, and program firmware-based MCLK switching setup.
- Clock helpers update DRAM channel width, fill missing max clock values, compute optimal DCFCLK/FCLK from UCLK bandwidth, and rebuild the DML instance when the bounding box changes.
- Dummy latency search iterates the four-entry dummy p-state table until DML validation reports `dm_allow_self_refresh_and_mclk_switch`, falling back to the highest dummy latency on impossible failure.
- Watermark range table construction initializes sets A, C, and D plus dummy p-state latencies; set B is present as commented guidance but disabled in this file.
- SoC patching queries BIOS for latency overrides and updates the global SoC bounding box when valid values are returned.

## Dependencies
- Includes DC resource, clock manager, register helper, DCN math/resource headers, SMU interface, `display_mode_vba_30.h`, and `dcn30_fpu.h`.
- Uses many shared DML/DC helpers: `dc_assert_fp_enabled`, `dml_init_instance`, DML watermark getters, `dml30_CalculateWriteBackDISPCLK`, `dcn30_internal_validate_bw`, firmware MCLK switching helpers, `dcn20_calculate_dlg_params`, and calculated DISPCLK/DPPCLK helpers.
- Reads BIOS and clock-manager data from `dc->ctx->dc_bios`, `dc->clk_mgr`, `bw_params`, `clk_table`, and `dummy_pstate_table`.
- Depends on `context->bw_ctx.dml.vba` outputs from earlier DML validation, especially voltage level, DCFCLK state, DRAM speed, p-state support, stutter period, and max MPC combine.

## Integration Points
- Resource validation and bandwidth code call these functions after building DML pipe arrays for DCN 3.0.
- The global `dcn3_0_ip` and `dcn3_0_soc` feed `dml_init_instance()` and define the baseline model for all DCN 3.0 DML calculations.
- Watermark outputs populate `context->bw_ctx.bw.dcn.watermarks` for hardware and firmware programming.
- DLG programming is delegated to the DCN 2.0 DLG calculation path after DCN 3.0 watermarks and clocks are chosen.
- Clock manager firmware tables and BIOS SoC bounding box data can override default latency and clock assumptions before programming.

## Risks
- Functions require floating-point context; missing `dc_assert_fp_enabled()` discipline around callers would be a kernel FPU safety issue.
- `dcn3_0_soc` is global mutable state. BIOS patching, DRAM channel width updates, and bounding-box updates affect later DML initialization globally for this DCN 3.0 model.
- Watermark behavior depends on multiple mutable latency sources: firmware table entries, dummy p-state table, BIOS overrides, and restored p-state latency. Incorrect ordering can leave DML with the wrong latency.
- Firmware-based MCLK switching runs extra validation and mutates context state while searching dummy latencies; regressions may surface only on modes where natural p-state switching is unsupported.
- Writeback modeling collapses multiple writebacks on one plane into a single worst-case set because DML supports one writeback parameter set per pipe.
- Several defaults are placeholders or comments-marked uncertain values, so platform-specific tuning may be required outside this file.

## Test/Build Signals
- Build signal: successful AMD DCN 3.0 display driver compilation and linkage with the DCN 3.0 resource and clock-manager paths.
- Runtime signal: DML initialization should reflect updated VCO, clock limits, DRAM speed, and latency values after `dcn30_fpu_update_bw_bounding_box()`.
- Watermark signal: sets A, C, and D should be populated; set B is only active if firmware table validity is provided elsewhere.
- Validation signal: modes that cannot naturally switch p-state should exercise dummy latency search and firmware-based vblank stretch without assertion failure.
- Feature coverage should include writeback-enabled pipes, multiple writebacks on one plane, forced clocks, debug minimum clocks, BIOS latency overrides, and multiple UCLK/DCFCLK table entries.
