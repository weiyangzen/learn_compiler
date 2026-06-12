# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml/dcn301/dcn301_fpu.c

## Purpose
This file centralizes DCN 3.01 floating-point Display Mode Library setup and watermark/DLG calculation helpers. It defines the DCN 3.01 IP capabilities, default SoC bounding box, memory-specific watermark tables, and update routines that adapt DML inputs from BIOS and clock-manager data.

## Important APIs/Data Structures
- Public APIs: `dcn301_fpu_update_bw_bounding_box()`, `dcn301_fpu_set_wm_ranges()`, `dcn301_fpu_init_soc_bounding_box()`, and `dcn301_fpu_calculate_wm_and_dlg()`.
- Global DML tables: `dcn3_01_ip`, `dcn3_01_soc`, `ddr4_wm_table`, and `lpddr5_wm_table`.
- Internal helper: `calculate_wm_set_for_vlevel()` computes one `dcn_watermarks` set for a voltage level and watermark table entry.
- Uses `TO_DCN301_RES_POOL()` to recover the DCN 3.01 resource pool from the generic resource pool.

## Control Flow
`dcn301_fpu_update_bw_bounding_box()` copies the default SoC clock limits into scratch space, adapts maximum OTG/DPP counts from the resource pool, updates channel count from `bw_params`, derives per-state clock limits from `clk_bw_params`, duplicates the final clock level, applies dentist VCO and optional debug DRAM latency overrides, then reinitializes `dc->dml` with `DML_PROJECT_DCN30`.

`dcn301_fpu_init_soc_bounding_box()` applies BIOS-provided DRAM clock-change and self-refresh latencies when present.

`dcn301_fpu_calculate_wm_and_dlg()` computes watermark sets D, C, B, and A using different voltage-level selections, updates per-pipe DISPCLK/DPPCLK from DML results or forced/debug clocks, then delegates DLG register derivation to `dcn20_calculate_dlg_params()`.

## Dependencies
- Includes `resource.h`, `clk_mgr.h`, `dcn20/dcn20_resource.h`, `dcn301/dcn301_resource.h`, `clk_mgr/dcn301/vg_clk_mgr.h`, `dml/dcn20/dcn20_fpu.h`, and `dcn301_fpu.h`.
- Requires DML functions such as `dml_init_instance()`, `get_wm_urgent()`, `get_wm_stutter_enter_exit()`, `get_wm_stutter_exit()`, `get_wm_dram_clock_change()`, `get_wm_memory_trip()`, `get_fraction_of_urgent_bandwidth()`, `get_fraction_of_urgent_bandwidth_imm_flip()`, `get_urgent_latency()`, `get_dispclk_calculated()`, `get_dppclk_calculated()`, and `dcn20_calculate_dlg_params()`.
- All public routines assert that FPU access is active through `dc_assert_fp_enabled()`.

## Integration Points
- Called by DCN 3.01 resource and bandwidth-management paths when initializing DML, updating bounding boxes, programming SMU watermark ranges, and calculating watermarks/DLG outputs.
- Consumes clock-manager `clk_bw_params`, `wm_table` entries, debug clock overrides, and resource-pool pipe counts.
- Produces updated `dc->dml`, `context->bw_ctx.dml`, `context->bw_ctx.bw.dcn.watermarks`, and per-pipe clock settings used by later validation and hardware programming.

## Risks
- The global `dcn3_01_soc` and `dcn3_01_ip` tables are mutated in place; repeated updates depend on call ordering and prior initialization state.
- `dcn301_fpu_update_bw_bounding_box()` assumes `clk_table->num_entries` is nonzero and indexes derived states into fixed arrays.
- Watermark calculations temporarily overwrite DML SoC latency fields and restore only DRAM clock-change latency, leaving self-refresh fields set to the table entry for the active calculation context.
- Forced/debug clocks can mask clock-table problems during validation.
- Duplicating the last clock level changes `num_states` semantics compared with the raw clock table and should be kept in sync with DML expectations.

## Test/Build Signals
- Build must resolve DCN 3.01 resource-pool types, clock-manager types, and DCN 2.0 FPU helper functions.
- Useful validation includes clock tables with explicit and missing DISPCLK/DPPCLK values, debug DRAM latency override, DDR4 versus LPDDR5 watermark table entries, forced clocks, and minimum display/DPP clock debug settings.
- Runtime assertion signals include missing clock-table entries and calls made without FPU access enabled.
