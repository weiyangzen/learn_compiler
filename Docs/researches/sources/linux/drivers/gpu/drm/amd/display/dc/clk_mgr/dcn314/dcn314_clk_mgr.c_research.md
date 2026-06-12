# Research: sources/linux/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn314/dcn314_clk_mgr.c

## Purpose
This file implements the DCN 3.1.4 display clock manager. It owns clock initialization, clock update sequencing, watermark table construction, DPM table import from PMFW/SMU, and constructor/destructor wiring for `struct clk_mgr_dcn314`.

## Important APIs/Data Structures
- `dcn314_init_clocks()` resets `struct dc_clocks`, preserves `ref_dtbclk_khz`, enables p-state support by default, and computes the DP DTO source clock with spread-spectrum adjustment when SPLL SSC is enabled.
- `dcn314_update_clocks()` is the main runtime clock transition path for `dcfclk`, deep-sleep DCFCLK, DPPCLK, DISPCLK, DTBCLK, z-state, and idle power state.
- `dcn314_clk_mgr_construct()` initializes `clk_mgr_internal`, allocates GPU memory for `struct dcn314_watermarks` and `DpmClocks314_t`, obtains SMU version, reads boot clocks/spread-spectrum state, and optionally populates bandwidth parameters from the SMU DPM table.
- Static tables `dcn314_bw_params`, `ddr5_wm_table`, and `lpddr5_wm_table` seed clock limits and watermark latencies.
- `struct dcn314_ss_info_table` maps clock source selections to DPREFCLK spread-spectrum percentages.

## Control Flow
Construction sets function pointers through `dcn314_funcs`, allocates watermark/DPM buffers, queries SMU presence, chooses DDR5 or LPDDR5 watermark defaults, reads spread-spectrum data, and imports SMU DPM clocks when p-state support is enabled. Clock updates first handle z-state/DTBCLK/power-state transitions, then raise or lower DCFCLK and DCF deep sleep through SMU messages. DPPCLK and DISPCLK sequencing protects against underflow by clamping DPPCLK to at least 100 MHz, disabling affected OTGs around DISPCLK programming, and ordering global DPPCLK changes relative to per-DPP DTO updates. After programming clocks it sends `DMUB_CMD__CLK_MGR_NOTIFY_CLOCKS`.

## Dependencies
The file depends on common clock-manager helpers (`clk_mgr_internal.h`, `dce_clk_mgr.h`, `dcn20_clk_mgr.h`, `dcn30/dcn31` helpers), hardware register access through `reg_helper.h`, DC resource/link types, `dm_helpers` GPU memory allocation, DMUB command submission, and DCN314 SMU wrappers from `dcn314_smu.h`.

## Integration Points
`dcn314_funcs` plugs into the core `clk_mgr` interface with clock frequency queries, update/init callbacks, PME workaround, clock-state equality, and watermark notification. Watermark and DPM table transfers integrate with PMFW through SMU DRAM address messages. Clock updates integrate with DCCG DTO programming through the DCN20 helper and with DMCUB through the notify-clocks command.

## Risks
SMU table validity is guarded mostly by assertions, so malformed PMFW data can produce unusable bandwidth tables in debug builds or silent fallback behavior in release builds. The watermark range builder assumes at least one valid watermark and uses previous entries for retraining ranges. DISPCLK transitions rely on OTG disable/enable workarounds and active display counting, both of which are sensitive to link encoder state and virtual/DPMS-off streams. GPU-memory allocation failure falls back to static dummy buffers, which disables transfers because the MC address is zero.

## Test/Build Signals
Build coverage requires the AMD display driver configuration that includes DCN314 sources and their generated register definitions. Runtime validation signals include SMU logs for imported DPM levels, absence of SMU timeout warnings, successful DMUB clock notifications, and display stability during p-state, z-state, DTBCLK, and DISPCLK/DPPCLK transitions.
