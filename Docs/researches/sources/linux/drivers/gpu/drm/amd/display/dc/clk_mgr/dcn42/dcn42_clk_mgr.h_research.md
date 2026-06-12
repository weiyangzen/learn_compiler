# Research: sources/linux/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn42/dcn42_clk_mgr.h

## Purpose

This header declares the DCN42 display clock-manager interface, DCN42-specific clock-manager state, spread-spectrum table type, watermark table pointer wrapper, and helper functions shared with other DCN42 display components.

## Important APIs and Data Structures

- `NUM_CLOCK_SOURCES` and `DCN42_CLKIP_REFCLK` define local clock-source count and the 48 MHz CLKIP reference used for frequency calculations.
- `struct dcn42_smu_watermark_set` stores a watermark table pointer and GPU/MC address.
- `struct dcn42_ss_info_table` stores spread-spectrum divider and percentages.
- `struct clk_mgr_dcn42` embeds `struct clk_mgr_internal` and adds the SMU watermark set.
- Public functions cover clock equality, initialization, updates, construction, destruction, single-clock table copying, WCK ratio conversion, watermark building/notification, PME workaround, low-power state, max-clock queries, SMU presence, active-display detection, DPP/DTB DTO updates, SPLL SSC detection, DPM table reads, SMU clock population, FPGA updates, and DISPCLK readback.

## Control Flow

This header has no executable control flow, but it exposes both lifecycle and utility entry points used by the implementation. The normal path constructs a `clk_mgr_dcn42`, initializes clocks and bandwidth parameters, updates clocks for each `dc_state`, notifies watermark ranges, and destroys any allocated firmware-facing resources. Helper calls support DPM table conversion and runtime display activity checks.

## Dependencies

The header includes `clk_mgr_internal.h` and relies on surrounding definitions for DC state, clock types, bandwidth parameters, DCCG/SMU types, and `enum dcn_zstate_support_state`. It forward declares `struct dcn42_watermarks` and `struct dcn42_smu_dpm_clks` where possible to limit header coupling.

## Integration Points

The implementation in `dcn42_clk_mgr.c` fills a `clk_mgr_funcs` table with these functions. Other code can call exported helpers such as `dcn42_has_active_display`, `dcn42_notify_wm_ranges`, or `dcn42_get_max_clock_khz` when coordinating display power and clock policy. `dcn42_update_clocks_update_dpp_dto` and `dcn42_update_clocks_update_dtb_dto` are integration points with DCCG timing generation.

## Risks

The header declares `dcn42_has_active_display` twice, which is harmless for identical prototypes but is a source hygiene issue. It also declares `dcn42_get_active_display_cnt_wa` without a definition in the listed DCN42 C file, so the definition must exist elsewhere or linkage will fail when referenced. The public surface is broad for a generation-specific clock manager, increasing the chance that callers rely on helper details that should remain local.

## Test and Build Signals

Build signals include no duplicate-prototype warnings under the repository's warning policy and successful linkage for all declared non-static helpers. Runtime signals include correct construction/init/update/destroy sequencing, valid max-clock answers, successful watermark notification, and active-display detection matching stream/link state.
