# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml/dcn31/dcn31_fpu.c

## Purpose
This file centralizes floating-point Display Mode Library setup and watermark/DLG helpers for DCN 3.1-family hardware, including DCN 3.1, 3.15, and 3.16 variants. Its opening documentation states the design rule: functions in this file require the caller to enter an FPU-safe region, and public functions assert that FPU access is enabled.

## Important APIs/Data Structures
- Public helpers: `dcn31_zero_pipe_dcc_fraction()`, `dcn31_update_soc_for_wm_a()`, `dcn315_update_soc_for_wm_a()`, `dcn31_calculate_wm_and_dlg_fp()`, `dcn31_update_bw_bounding_box_fpu()`, `dcn315_update_bw_bounding_box_fpu()`, `dcn316_update_bw_bounding_box_fpu()`, `dcn_get_max_non_odm_pix_rate_100hz()`, and `dcn_get_approx_det_segs_required_for_pstate()`.
- IP tables: `dcn3_1_ip`, `dcn3_15_ip`, and `dcn3_16_ip`.
- SoC bounding boxes: static `dcn3_1_soc`, `dcn3_15_soc`, and `dcn3_16_soc`.
- Key output targets include `context->bw_ctx.bw.dcn.watermarks`, `context->bw_ctx.bw.dcn.clk`, per-pipe DPP clocks, `det_buffer_size_kb`, and `compbuf_size_kb`.

## Control Flow
`dcn31_zero_pipe_dcc_fraction()` clears luma/chroma DCC zero-size request fractions for one pipe entry.

`dcn31_update_soc_for_wm_a()` applies valid WM_A latency values from the clock-manager watermark table to the active DML SoC context. `dcn315_update_soc_for_wm_a()` does the same but substitutes dummy pstate latency unless DML reports DRAM clock change support in vactive.

`dcn31_calculate_wm_and_dlg_fp()` chooses DCFCLK for the requested voltage level, handles the zero-pipe case early, updates pipe clock config, computes Z8 watermark residency, calculates watermark set A, copies set A into B/C/D, computes per-pipe DISPCLK/DPPCLK with forced/debug overrides, calls `dcn20_calculate_dlg_params()`, derives p-state-change support, zeroes clocks for stream-only/no-plane configurations, records DET allocation per pipe, and computes remaining compbuf size.

The three bounding-box update functions rebuild DML clock limits for DCN 3.1, 3.15, and 3.16 respectively. DCN 3.1 and 3.16 copy default clock limits into scratch space and map each clock-table entry to the closest default level for non-voltage clocks. DCN 3.15 writes directly into `dcn3_15_soc.clock_limits[]`, uses maximum DISPCLK/DPPCLK for all states, derives DSCCLK from max DISPCLK, and sets VCO to twice max DISPCLK.

`dcn_get_max_non_odm_pix_rate_100hz()` and `dcn_get_approx_det_segs_required_for_pstate()` provide small numeric helpers for display clock/downspread and DET segment estimation.

## Dependencies
- Includes `resource.h`, `clk_mgr.h`, `dcn31/dcn31_resource.h`, `dcn315/dcn315_resource.h`, `dcn316/dcn316_resource.h`, `dml/dcn20/dcn20_fpu.h`, and `dcn31_fpu.h`.
- Uses shared DML helpers such as `dml_init_instance()`, `get_wm_*()`, `get_fraction_of_urgent_bandwidth*()`, `get_dispclk_calculated()`, `get_dppclk_calculated()`, `get_det_buffer_size_kbytes()`, and `dcn20_calculate_dlg_params()`.
- Reads runtime inputs from `dc`, `dc_state`, `clk_bw_params`, resource capabilities, debug settings, and DML VBA fields such as `DRAMClockChangeSupport`, `VoltageLevel`, `maxMpcComb`, and `DCFCLKState`.

## Integration Points
- Called by DCN 3.1-family resource paths after entering FPU context.
- Reinitializes `dc->dml` with variant-specific projects: `DML_PROJECT_DCN31` for DCN 3.1/3.16 and `DML_PROJECT_DCN315` for DCN 3.15.
- `dcn31_calculate_wm_and_dlg_fp()` bridges DML validation output into driver bandwidth state, including watermarks, clocks, p-state-change support, DET sizing, and compbuf sizing.
- The `update_soc_for_wm_a` function pointer in the resource pool determines whether generic DCN 3.1 or DCN 3.15 WM_A behavior is used.

## Risks
- Global static SoC tables are mutated during update, so per-device isolation depends on call ordering and driver architecture.
- `ASSERT(clk_table->num_entries)` guards clock-table presence, but fixed-size clock-limit arrays still require `num_entries` to stay within expected bounds.
- DCN 3.15 pstate behavior depends on DML VBA support state; stale or mismatched VBA results can select dummy latency incorrectly.
- `dcn31_calculate_wm_and_dlg_fp()` copies watermark set A into B/C/D, so this file does not model separate watermark ranges for those sets.
- DET sizes above 384 KB are halved before total DET accounting, which is hardware-policy-sensitive and should be tested with high-resolution and multi-pipe configurations.
- The documented FPU discipline is external: public functions assert FPU state but do not enter/exit it themselves.

## Test/Build Signals
- Build should verify all three variant resource headers and shared DCN 2.0 FPU helpers are available.
- Runtime tests should cover zero-pipe states, stream-without-plane states, forced clocks, debug minimum clocks, WM_A valid/invalid entries, DCN 3.15 vactive pstate support, and each bounding-box variant.
- Validation should inspect watermarks, p-state-change support, per-pipe DPP clocks, DET allocations, compbuf size, and DML project selection after update.
- Assertion signals include missing FPU context, empty clock tables, and any downstream DML register/timing violations from `dcn20_calculate_dlg_params()`.
