# Research: sources/linux/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn316/dcn316_clk_mgr.c

## Purpose
This file implements the DCN 3.1.6 clock manager. It handles clock updates, low-power state transitions, watermark generation, SMU DPM-table import, bandwidth-parameter population, and lifecycle wiring.

## Important APIs/Data Structures
- `dcn316_update_clocks()` updates DTBCLK, power state, DCFCLK, deep-sleep DCFCLK, DPPCLK, DISPCLK, DPP DTOs, and DMUB clock notifications.
- `dcn316_clk_mgr_construct()` initializes the object, allocates watermark and DPM buffers, queries SMU, seeds default VCO/DPREFCLK values, selects memory-specific watermark tables, and optionally imports PMFW DPM data.
- `dcn316_clk_mgr_helper_populate_bw_params()` builds bandwidth clock entries from `DpmClocks_316_t`, using DF p-states and voltage-matched DCF/SOC clocks.
- `dcn316_build_watermark_ranges()` produces firmware watermark ranges from the generic clock bandwidth watermark table.
- `find_clk_for_voltage()` maps voltage levels to the closest lower/equal clock entry.

## Control Flow
Clock update logic mirrors DCN315 with a few DCN316 differences: active display count is computed only when attempting low-power entry, OTG disable can trigger for missing stream link encoders, and DTBCLK toggling uses DCN316 SMU messages. DPPCLK is clamped to at least 100 MHz. Constructor uses a fixed 2.5 GHz dentist VCO because register reading was disabled during bring-up, then populates bandwidth parameters from SMU only if p-state is enabled and BIOS integrated info exists.

## Dependencies
Dependencies include common DCCG and clock-manager internals, `dce12` DP reference helpers, DCN20 DPP DTO update helper, DCN31 init/equality helpers, core DC/link types, DMUB service, `dm_helpers`, and DCN316 SMU declarations.

## Integration Points
`dcn316_funcs` connects the implementation to the generic `clk_mgr` callbacks. SMU wrappers from `dcn316_smu.c` perform all PMFW messages. DCCG DTO programming and DMUB clock notification integrate the new clock state with display timing hardware and firmware.

## Risks
The fixed dentist VCO fallback can become stale if hardware assumptions change. DPM table import assumes at least one valid DF p-state and uses assertions on malformed data. Watermark construction assumes valid generic watermark entries. Display/OTG workarounds depend on link encoder and stream state correctness. Allocation fallback to dummy buffers disables firmware table transfer.

## Test/Build Signals
Build coverage must include DCN316 headers, MP 13.0.8 SMU headers, and common DCN clock helpers. Runtime signals include successful SMU version, plausible DPM table-derived bandwidth entries, no SMU timeout reports, correct low-power/mission-mode transitions, and no display underflow during DPPCLK/DISPCLK changes.
