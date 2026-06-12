# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml/dcn20/dcn20_fpu.c

## Purpose

This file centralizes floating-point-sensitive Display Mode Library work for DCN2.0, DCN2.01, and DCN2.1. It defines DML IP/SOC defaults and watermark tables, populates DML pipe/writeback inputs from `dc_state`, calculates clocks, watermarks, DLG/RQ/TTU programming, patches bounding boxes from firmware/debug data, and validates bandwidth for DCN2x modes.

Like the DCN10 FPU file, it documents that callers must enable FP protection before entering public functions here. Public functions assert that state with `dc_assert_fp_enabled()` rather than starting/ending FP protection locally.

## Important APIs/Data Structures

Global DML defaults include `dcn2_0_ip`, `dcn2_0_nv14_ip`, `dcn2_1_ip`, `dcn2_0_soc`, `dcn2_0_nv14_soc`, `dcn2_0_nv12_soc`, and `dcn2_1_soc`. These describe IP capabilities, clock-limit tables, latency assumptions, memory geometry, VM support, DSC/ODM/writeback support, scaler limits, and urgent/stutter/pstate behavior for several ASIC families.

Watermark presets include `ddr4_wm_table_gs`, `lpddr4_wm_table_gs`, `lpddr4_wm_table_with_disabled_ppt`, `ddr4_wm_table_rn`, `ddr4_1R_wm_table_rn`, and `lpddr4_wm_table_rn`.

The main exported functions are:

- `dcn20_populate_dml_writeback_from_context()` and `dcn201_populate_dml_writeback_from_context_fpu()`: fill DML writeback parameters from stream writeback state.
- `dcn20_fpu_set_wb_arb_params()`: computes MCIF writeback arbitration watermarks.
- `dcn20_populate_dml_pipes_from_context()` and `dcn21_populate_dml_pipes_from_context()`: translate active DC pipes into `display_e2e_pipe_params_st`.
- `dcn20_calculate_wm()` and `dcn20_calculate_dlg_params()`: compute watermark sets and per-pipe DLG/RQ/TTU programming for DCN2.0.
- `dcn20_validate_bandwidth_fp()` and `dcn21_validate_bandwidth_fp()`: public bandwidth validation entry points.
- `dcn20_update_bounding_box()`, `dcn20_cap_soc_clocks()`, `dcn20_patch_bounding_box()`, and `dcn21_update_bw_bounding_box_fpu()`: update SOC clock limits and latency values from SMU/clock-manager/debug data.
- `dcn20_fpu_set_wm_ranges()`, `dcn20_fpu_adjust_dppclk()`, and `dcn21_clk_mgr_set_bw_params_wm_table()`: smaller FPU helpers for watermark ranges, DPPCLK adjustment, and retraining watermark setup.

## Control Flow

DML pipe population begins in `dcn20_populate_dml_pipes_from_context()`. It first determines whether active streams have synchronized timing/vblank, then iterates active `pipe_ctx` entries and fills DML destination timing, output type, DSC, dynamic metadata, audio, cursor count, ODM combine mode, hsplit groups, output encoding/bpp, and source geometry. No-plane pipes get a capped 1080p synthetic source, while plane-backed pipes copy viewport, surface, pitch, DCC, rotation, scale ratios, taps, swizzle, macro tile, and source format from `dc_plane_state` and scaler data. The function finishes by delegating writeback population through the resource-pool callback. DCN2.1 reuses this and then enables GPUVM and hostvm based on hubbub RIOMMU state.

Bandwidth validation for DCN2.0 enters `dcn20_validate_bandwidth_fp()`. In fast modes it calls the internal validator directly. In programming mode it first validates with full DRAM clock-change latency, records pstate support, and if necessary retries with dummy pstate latency. The internal validator calls `dcn20_fast_validate_bw()` to choose voltage level, pipe split mapping, and support status. If validation succeeds and programming is requested, it calls `dcn20_calculate_wm()` and `dcn20_calculate_dlg_params()`.

`dcn20_calculate_wm()` writes per-pipe required DISPCLK/DPPCLK from DML VBA results, repopulates pipes if DML split count differs from current pipe count, then computes watermark sets B, C, D, and A using DML getters. `dcn20_calculate_dlg_params()` writes selected clocks into `context->bw_ctx.bw.dcn.clk`, sets pstate and DTBCLK support, assigns per-pipe DPP clocks and DLG destination timing, computes compbuf size, calls DML RQ/DLG register getters, and stores zstate support from `decide_zstate_support()`.

DCN2.1 validation follows a parallel path through `dcn21_validate_bandwidth_fp()`, `dcn21_fast_validate_bw()`, `dcn21_calculate_wm()`, and the shared `dcn20_calculate_dlg_params()`. The DCN2.1 watermark path uses clock-manager `wm_table` entries, patches watermark latencies from debug overrides, and computes sets A-D with `calculate_wm_set_for_vlevel()`.

Bounding-box update flows take SMU or clock-manager data and rewrite DML SOC clock limits. `dcn20_update_bounding_box()` rebuilds voltage states from UCLK states and max clocks, duplicates the last state for DML expectations, and records state count. `dcn20_cap_soc_clocks()` caps states to reported maximum clocks and removes duplicate states. `dcn21_update_bw_bounding_box_fpu()` maps clock-manager table entries onto closest default DCN2.1 voltage levels, inserts a low DF pstate level, duplicates the last state, and reinitializes `dc->dml`.

## Dependencies

The file depends on shared resource and clock-manager types via `resource.h`, `clk_mgr.h`, `dchubbub.h`, `dcn20/dcn20_resource.h`, `dcn21/dcn21_resource.h`, `clk_mgr/dcn21/rn_clk_mgr.h`, `link_service.h`, `dcn20_fpu.h`, and `dc_state_priv.h`.

It relies heavily on DML functions and VBA fields, including `dcn20_fast_validate_bw()`, `dcn21_fast_validate_bw()`, watermark getters such as `get_wm_urgent()`, `get_wm_stutter_exit()`, `get_wm_dram_clock_change()`, `get_wm_memory_trip()`, `get_urgent_latency()`, DLG/RQ function pointers in `context->bw_ctx.dml.funcs`, `dml_init_instance()`, `dml_get_status_message()`, and `CalculateWriteBackDISPCLK()`.

Other key dependencies are resource callbacks (`set_mcif_arb_params`, `populate_dml_writeback_from_context`, optional `populate_dml_pipes`), link-service DP 128b/132b detection, stream/plane/subvp helpers, ASIC revision macros, clock-manager bandwidth tables, hubbub RIOMMU state, `dc_assert_fp_enabled()`, and trace/log macros.

## Integration Points

The central integration point is `context->bw_ctx`: validation reads DML VBA results and writes DCN clock, watermark, pstate, zstate, compbuf, and DLG/RQ/TTU fields. The file also writes per-pipe `det_buffer_size_kb`, `unbounded_req`, `plane_res.bw.dppclk_khz`, `pipe_dlg_param`, and register structs in `context->res_ctx.pipe_ctx`.

It integrates with clock and power management through `pp_smu_nv_clock_table`, UCLK state arrays, `clk_bw_params`, watermark tables, and SMU watermark range structures. It integrates with link/output behavior through stream signals, DP2 128b/132b detection, DSC configuration, audio info, adaptive sync startup adjustment, and writeback parameters.

DCN2.1 bounding-box updates mutate global `dcn2_1_soc` and `dcn2_1_ip` before reinitializing `dc->dml`, so resource-pool capacity and clock-manager data are reflected in DML. Writeback paths integrate with both older one-writeback assumptions and DCN2.01 multi-writeback selection by choosing the worst calculated writeback DISPCLK.

## Risks

FPU misuse is the first risk: every public function assumes caller-managed FP protection and asserts it. Any new call path must preserve that convention.

This file performs many unit conversions between kHz, MHz, MTS, us, ns, bpp, and fixed-point scaler ratios. Incorrect conversion can overclock, underclock, or under-program watermarks. DML convention details are also subtle, such as DML reading only `pipes[0]` for voltage/DCF/SOC clocks in watermark calculations and requiring a duplicated last voltage state.

Pipe population must stay aligned with DC resource topology. Hsplit, MPC combine, ODM combine, SubVP phantom pipes, no-plane streams, stereo exceptions, and split-group selection all affect DML's view of the mode. Mismatches can cause validation success with invalid programming, or validation failure for a valid topology.

The pstate fallback in `dcn20_validate_bandwidth_fp()` assumes dummy pstate validation should always work if full pstate does not. If future DML behavior invalidates that assumption, the current code asserts. DCN2.1 watermark calculation also mutates DML SOC latency fields temporarily, so restoration bugs would contaminate later calculations.

Several global SOC/IP structs are mutable (`dcn2_1_soc`, `dcn2_1_ip`). Updating them from per-device clock data can be risky if multiple devices or reinitialization paths share process-global state.

## Test/Build Signals

Build signals include successful compilation with DCN2.0/DCN2.1 resource support, no missing DML VBA fields, no callback signature mismatches, and clean references to DML watermark/DLG helpers. Because much of this file is DML-structure glue, struct-field drift should be caught at compile time.

Runtime validation should cover `DC_VALIDATE_MODE_FAST` and `DC_VALIDATE_MODE_AND_PROGRAMMING`, full and dummy pstate paths, DCN2.0 and DCN2.1 ASIC families, DP/HDMI/eDP/MST/DP2 outputs, DSC, ODM combine, MPC split, no-plane streams, writeback, adaptive sync, SubVP phantom pipes, GPUVM/hostvm on DCN2.1, and clock-manager watermark table updates. Strong signals are no `dc_assert_fp_enabled()` warnings, no bandwidth validation warnings for known-good modes, stable DLG/RQ register programming, correct pstate/zstate support flags, and sane watermark ranges reported to SMU.
