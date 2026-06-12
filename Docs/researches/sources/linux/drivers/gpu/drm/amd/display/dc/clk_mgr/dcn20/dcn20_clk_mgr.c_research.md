# Research: sources/linux/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn20/dcn20_clk_mgr.c

## Purpose

This file implements the DCN 2.0 clock manager for Navi-class display hardware. It owns dentist divider programming, DPP DTO updates, SMU voltage/frequency requests, p-state handshakes, memory-clock constraints, and DP/PHY clock notification.

## Important APIs/Data Structures

- `dcn20_clk_mgr_construct()` initializes `struct clk_mgr_internal` with DCN2 registers, masks, DCCG, VCO, DPREFCLK, and function table.
- `dcn2_update_clocks()` is the main clock update callback.
- `dcn20_update_clocks_update_dentist()` programs DISPCLK and DPPCLK dentist dividers, including special handling around divider 127.
- `dcn20_update_clocks_update_dpp_dto()` updates per-DPP DTOs through DCCG.
- `dentist_get_did_from_divider()` converts scaled dividers to dentist IDs.
- `dcn2_read_clocks_from_hw_dentist()` reconstructs current clocks from hardware dividers.

## Control Flow

Construction reads the DPREFCLK divider and PLL request register, derives dentist VCO frequency, sets a fallback if needed, disables DFS bypass for dGPU, and reads spread-spectrum data. Clock initialization clears state and assumes p-state support at boot. Updates optionally force-reset clocks from hardware on resume or debug force, notify SMU display count, apply debug minimum DCFCLK, send hard-min requests for DCF/SOC/UCLK/deep-sleep clocks, maintain p-state handshake state, and handle DISPCLK/DPPCLK ordering. When lowering DPPCLK, DTOs are raised before the global reference is lowered; when raising, dentist reference clocks are raised before DTOs are lowered.

## Dependencies

The file uses DCN, CLK, and Navi register offset/mask headers, `dccg.h`, DCE clock helpers, `dm_helpers.h`, PP SMU Navi callbacks, DMCU PSR hooks, fixed-point math, resource pipe helpers, and shared clock helper predicates.

## Integration Points

The public `clk_mgr_funcs` table plugs into DC bandwidth prepare/optimize, DP reference queries, clock state comparisons, clock information queries, link-rate notifications, and PME workaround handling. It coordinates with DCCG for DTOs, PP SMU for voltage and p-state requirements, stream encoders for FIFO adjustment during risky divider changes, and DMCU for PSR wait loops.

## Risks

The dentist divider 127 workaround manipulates FIFO error detection and pixel insertion/drop on OTG masters; mistakes can cause visible corruption. Forced clock and resume paths rely on reading valid VCO/divider hardware state. Ordering between UCLK p-state handshakes, DPP DTOs, and dentist programming is critical for avoiding underflow. Optional PP SMU callbacks mean behavior can vary by platform or firmware support.

## Test/Build Signals

Build coverage requires DCN2 register macro expansion and PP SMU function types. Runtime signals include clean modesets, clock readback through dentist registers, correct p-state support toggles, stable DPP DTO programming across `safe_to_lower` phases, and link-rate changes updating PHYCLK hard-min requests.
