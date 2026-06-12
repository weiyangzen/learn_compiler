# Research: sources/linux/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn10/rv1_clk_mgr.c

## Purpose

This file implements the Raven 1 DCN clock manager. It wires the generic `clk_mgr` callbacks to Raven-specific clock update policy, VBIOS SMU DISPCLK programming, DCE DP reference helpers, and DPP clock divider sequencing.

## Important APIs/Data Structures

- `rv1_clk_mgr_construct()` initializes `struct clk_mgr_internal`, assigns `rv1_clk_funcs`, and records spread-spectrum, DPREFCLK, dentist VCO, and DFS bypass state.
- `rv1_update_clocks()` is the main runtime callback for applying `struct dc_clocks` from `context->bw_ctx.bw.dcn.clk`.
- `ramp_up_dispclk_with_dpp()` coordinates DISPCLK and DPP divider updates around pipe DPP programming.
- `rv1_determine_dppclk_threshold()` computes an intermediate DISPCLK threshold when switching between divided and non-divided DPPCLK.
- `rv1_clk_funcs` and `rv1_clk_internal_funcs` are the exported function tables for DC and internal clock programming.

## Control Flow

Construction sets the base context, PP SMU pointer, callback tables, DPREFCLK defaults, VCO frequency from BIOS or firmware info, optional DFS bypass, and spread-spectrum data. Clock initialization clears current `dc_clocks`. Runtime updates first honor `skip_clock_update`, notify display count when entering/leaving display-off in the safe phase, decide whether clocks are increasing or lowering, then update PHY/F/DCF/deep-sleep DCF tracking. Voltage-related FCLK and DCFCLK SMU requests are sent before DISPCLK/DPPCLK increases and after decreases. DISPCLK changes route through `ramp_up_dispclk_with_dpp()`, which programs an intermediate DISPCLK if needed, updates DPP clock controls on active pipes, and then applies the final target.

## Dependencies

The file depends on `clk_mgr_internal.h`, `core_types.h`, `dce100/dce_clk_mgr.h`, `dce112/dce112_clk_mgr.h`, `rv1_clk_mgr_vbios_smu.h`, and `rv1_clk_mgr_clk.h`. It uses PP SMU Raven callbacks, DC resource pool pipe/DPP objects, DMCU PSR wait-loop hooks, BIOS integrated information, debug options, and shared helpers such as `should_set_clock()` and `clk_mgr_helper_get_active_display_cnt()`.

## Integration Points

`rv1_clk_mgr_construct()` is called by the AMD display resource construction path for Raven 1 ASICs. The callback table integrates with DC bandwidth prepare/optimize flows via `.update_clocks`, with DP reference queries via `dce12_get_dp_ref_freq_khz`, and with audio/display resume PME handling through `.enable_pme_wa`. The internal function table sends DISPCLK changes through the VBIOS SMU path and DPREFCLK changes through DCE112.

## Risks

DPP divider sequencing is timing-sensitive because DPPCLK is not locked by the OTG master lock during plane updates. Lowering DPPCLK too early can create p-state warnings or underflow during pipe split transitions. The function mutates `new_clocks->fclk_khz` when debug forcing is enabled, so callers must treat that clock structure as writable. Missing PP SMU callbacks are tolerated, but then voltage and hard-min behavior depends on external firmware or display requirement paths. Incorrect dentist VCO or DFS bypass detection would produce wrong clock calculations.

## Test/Build Signals

Build coverage requires this file to compile with the Raven DCN10 clock manager objects and PP SMU structs. Runtime signals include successful modesets across prepare/optimize bandwidth phases, DPP divider changes during pipe split, PSR wait-loop updates after DISPCLK changes, and absence of underflow/p-state warnings when `safe_to_lower` toggles.
