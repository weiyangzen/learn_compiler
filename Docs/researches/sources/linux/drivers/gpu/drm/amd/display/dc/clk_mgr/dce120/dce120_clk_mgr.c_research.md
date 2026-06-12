# Research: sources/linux/drivers/gpu/drm/amd/display/dc/clk_mgr/dce120/dce120_clk_mgr.c

## Purpose
`dce120_clk_mgr.c` specializes clock management for DCE12/Vega-class hardware. It sets DCE12 clock caps, uses DCE112 BIOS clock programming, tracks fixed DPREFCLK defaults, and handles DCE12.1 XGMI spread-spectrum adjustment.

## Important APIs/Data Structures
Exports include `dce120_clk_mgr_construct` and `dce121_clk_mgr_construct`. Local functions include `dce121_clock_patch_xgmi_ss_info` and `dce12_update_clocks`. Important structures include `clk_mgr_internal`, `state_dependent_clocks`, `dm_pp_clock_for_voltage_req`, and `spread_spectrum_info`.

## Control Flow
Construction starts from `dce_clk_mgr_construct`, overwrites DCE12 clock caps, sets `dprefclk_khz` to 600 MHz, and installs DCE12 functions. DCE12.1 construction raises DPREFCLK to 625 MHz and, if XGMI is enabled, reads XGMI spread-spectrum data from BIOS and stores it in the DPREFCLK spread-spectrum fields. `dce12_update_clocks` computes maximum pixel clock, applies the 15% non-DFS-bypass workaround, optionally adjusts display clock for XGMI spread spectrum, programs display clock through `dce112_set_clock`, applies voltage requests for display clock and PHY clock, and updates DCE11 powerplay display requirements.

## Dependencies
The file includes `core_types.h`, `clk_mgr_internal.h`, DCE112 and DCE110 clock-manager headers, its own header, base DCE clock manager, and `dce120_hwseq.h`. It depends on BIOS spread-spectrum queries, DCE120 hardware-sequencer XGMI detection, DCE112 set-clock behavior, and powerplay voltage request APIs.

## Integration Points
`clk_mgr.c` constructs DCE120 for AI-family ASICs and DCE121 for Vega20. This file reuses DCE112 clock programming and DCE11 powerplay display configuration, while providing DCE12-specific voltage requests and DPREFCLK behavior.

## Risks
XGMI spread-spectrum info overwrites DPREFCLK spread-spectrum state, which is intentional but easy to misread. Display clock and PHY clock voltage requests are separate, so missed `should_set_clock` decisions can leave stale voltage requirements. The 15% workaround persists from DCE11 and affects requested clocks.

## Test/Build Signals
Build coverage comes from DCE120 manager compilation. Runtime validation should include AI/Vega and Vega20 paths, XGMI enabled/disabled systems, display clock voltage requests, PHY clock requests for high link rates, and DPREFCLK frequency reporting.
