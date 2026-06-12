# Research: sources/linux/drivers/gpu/drm/amd/display/dc/inc/hw/clk_mgr.h

## Purpose
`clk_mgr.h` defines the public display clock manager abstraction. It tracks clock limits, watermark ranges, current clock state, SMU interaction hooks, clock register snapshots, and callbacks to update display-related clocks and power states.

## Important APIs/data structures
The header defines watermark set constants, minimum DISPCLK/DPPCLK values, DPM table sizing, and `enum clk_type` for DCFCLK, FCLK, MCLK, SOCCLK, DTBCLK, DISPCLK, DPPCLK, and DSCCLK.

ASIC-specific register snapshot structs include `dcn3_clk_internal`, `dcn35_clk_internal`, `dcn301_clk_internal`, `dcn42_clk_internal`, `rv1_clk_internal`, and `rn_clk_internal`. Clock tables are represented by `struct clk_limit_table_entry`, `struct clk_limit_num_entries`, `struct clk_limit_table`, watermark range structs, `struct wm_table`, `struct dummy_pstate_entry`, and `struct clk_bw_params`.

`struct clk_mgr_funcs` provides clock update, reference-clock queries, low-power entry/exit, IPS support, clock initialization, register dumping, workarounds, clock query, equality checks, watermark notification, link-rate notification, hard min/max memory clock controls, SMU presence checks, dentist DISPCLK query, SmartMux switching, and max-clock queries.

`struct clk_mgr` stores context, function table, current clocks, PSR/cache flags, SMU override flags, DP reference/DTO clocks, dentist VCO, boot snapshot, bandwidth parameters, and SMU watermark ranges.

## Control flow
Validation computes target clocks and watermarks. Commit calls `update_clocks` with `safe_to_lower` to raise or lower clocks in the correct phase, notifies firmware of watermark ranges, adjusts hard min/max memory clocks, and exits or enters optimized power states as needed.

## Dependencies
The header includes `dc.h` and `dm_pp_smu.h` and forward-declares DCCG for creation.

## Integration points
`dc_state` stores a `clk_mgr`; `resource_funcs` updates clock bounding boxes; HWSS uses clock manager power optimization helpers. DCCG and SMU/PowerPlay are primary hardware/firmware integration points.

## Risks
Clock units switch between KHz and MHz across fields. Duplicate macro definitions and suspicious duplicate fields such as `dispclk_pypass` require compile coverage. Incorrect `safe_to_lower` handling can cause underflow or power waste.

## Test/build signals
Build signals include clock-manager implementations and vtable initializers. Runtime signals include correct clock ramping during modeset, watermark notification to SMU, suspend/resume clock restoration, stable PSR/low-power transitions, and no underruns during clock lowering.
