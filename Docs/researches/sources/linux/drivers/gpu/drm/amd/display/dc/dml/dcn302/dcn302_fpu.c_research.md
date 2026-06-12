# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml/dcn302/dcn302_fpu.c

## Purpose
This file defines DCN 3.02 DML IP/SoC parameters and the floating-point routines that update the bandwidth bounding box from runtime clock and BIOS data. It focuses on building a DCFCLK/UCLK voltage-state table suitable for DML validation.

## Important APIs/Data Structures
- Public APIs: `dcn302_fpu_update_bw_bounding_box()` and `dcn302_fpu_init_soc_bounding_box()`.
- Global DML tables: `dcn3_02_ip` and `dcn3_02_soc`.
- Internal helper: `dcn302_get_optimal_dcfclk_fclk_for_uclk()` estimates optimal DCFCLK/FCLK from UCLK, channel count, channel width, return bus width, fabric return width, and bandwidth-use percentages.
- Uses `DC__VOLTAGE_STATES`, `MAX_NUM_DPM_LVL`, and `clk_bw_params` clock-table entries to synthesize bounded voltage states.

## Control Flow
`dcn302_fpu_update_bw_bounding_box()` first updates memory channel count and channel width from BIOS when available, then updates the dentist VCO in both the local SoC table and `dc->dml`. If the first clock-table entry has memory clock data, it scans DPM entries for maximum DCFCLK, DISPCLK, DPPCLK, and PHYCLK values.

The function adjusts fixed DCFCLK STA targets against the discovered maximum DCFCLK, computes optimal DCFCLK per UCLK, computes required UCLK per DCFCLK target, merges both sequences into final `dcfclk_mhz[]` and `dram_speed_mts[]` arrays, rejects too many states, populates `dcn3_02_soc.clock_limits[]`, and reinitializes `dc->dml` and current-state DML with `DML_PROJECT_DCN30`.

`dcn302_fpu_init_soc_bounding_box()` updates DRAM clock-change and self-refresh latencies from BIOS-provided 100 ns units.

## Dependencies
- Includes `resource.h`, `clk_mgr.h`, `dcn20/dcn20_resource.h`, `dcn302/dcn302_resource.h`, `dml/dcn20/dcn20_fpu.h`, and `dcn302_fpu.h`.
- Depends on `dc->ctx->dc_bios->vram_info`, `dc->clk_mgr->dentist_vco_freq_khz`, `bw_params->clk_table`, and DML initialization through `dml_init_instance()`.
- All public routines require active FPU access and call `dc_assert_fp_enabled()`.

## Integration Points
- Called by DCN 3.02 resource/bandwidth code when the clock manager has populated clock limits.
- Updates both `dc->dml` and `dc->current_state->bw_ctx.dml` when a current state exists, keeping validation and active-state contexts aligned.
- The resulting DML project is initialized as `DML_PROJECT_DCN30`, indicating reuse of DCN 3.0 DML equations with DCN 3.02-specific parameters.

## Risks
- The loop scanning `MAX_NUM_DPM_LVL` reads clock-table entries beyond `num_entries` if the table is sparsely initialized; correctness relies on unused entries being zeroed.
- `num_states > MAX_NUM_DPM_LVL` triggers `ASSERT(0)` and returns without reinitializing DML, leaving the previous bounding box active.
- `dcn3_02_soc` is global mutable state and can retain updates across calls.
- Fixed DCFCLK STA targets are policy inputs; incorrect target maintenance can bias voltage-state synthesis.
- The code only updates DML when memory clock data exists in entry zero; missing memory clocks leave the previous/default bounding box.

## Test/Build Signals
- Build validation should resolve DCN 3.02 resource headers, DML FPU helpers, and clock/BIOs structures.
- Runtime tests should cover clock tables with max DCFCLK below, equal to, and above the highest STA target; multiple UCLK states; absent BIOS channel data; and absent entry-zero memory clock.
- Assertion coverage should include the too-many-states path and calls without FPU enabled.
