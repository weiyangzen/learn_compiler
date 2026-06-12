# Research: sources/linux/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn201/dcn201_clk_mgr.c

## Purpose

This file implements the DCN 2.0.1 clock manager for Cyan Skillfish-style hardware. It is a smaller DCN2-derived manager that updates local clock state and uses shared DCN2 dentist/DPP DTO helpers without direct PP SMU programming.

## Important APIs/Data Structures

- `dcn201_clk_mgr_construct()` initializes register tables, DCCG, DPREFCLK, dentist VCO, DFS bypass, and spread-spectrum state.
- `dcn201_update_clocks()` applies clock changes from bandwidth context.
- `dcn201_init_clocks()` clears clocks and seeds p-state support plus max DISPCLK/DPPCLK limits.
- `dcn201_funcs` exposes `.update_clocks`, `.init_clocks`, `.get_clock`, and DP reference callbacks.
- Local `clk_mgr_regs`, `clk_mgr_shift`, and `clk_mgr_mask` bind the DCN201 register layout.

## Control Flow

Construction reads DPREFCLK from `CLK4_CLK2_CURRENT_CNT`, derives dentist VCO from `CLK4_CLK_PLL_REQ`, applies fallbacks, enables DFS bypass if BIOS capability allows, and reads spread-spectrum data. Updates skip when requested, refresh hardware clocks on resume/debug force, adjust in-memory PHY/DCF/SOC/deep-sleep/DRAM/p-state values via `should_set_clock()`, and then sequence DPP DTO and dentist updates using DCN20 helpers.

## Dependencies

The file depends on DCN201 and CLK 11.0.1 offset/mask headers, `cyan_skillfish_ip_offset.h`, `dcn20/dcn20_clk_mgr.h`, DCE DP reference helpers, DCCG, BIOS integrated info, debug options, and shared DC clock helper predicates.

## Integration Points

`dcn201_clk_mgr_construct()` is called by DCN201 resource setup. The function table integrates with DC bandwidth updates and reuses `dcn2_get_clock()` for public clock queries. Shared DCN20 dentist and DPP DTO helpers are the main hardware programming integration.

## Risks

The absence of PP SMU hard-min calls means this manager assumes another layer or fixed platform policy handles voltage/frequency constraints. Register-derived DPREFCLK/VCO fallbacks must be correct for target hardware. The update code keeps p-state fields but does not notify SMU, so state may be informational unless consumed elsewhere.

## Test/Build Signals

Build signals include successful expansion of DCN201 register macros and linkage to DCN20 helpers. Runtime signals include correct boot DPREFCLK/VCO readback, stable modesets after resume force-reset, and DPP/DISPCLK changes applying through shared dentist and DCCG programming.
