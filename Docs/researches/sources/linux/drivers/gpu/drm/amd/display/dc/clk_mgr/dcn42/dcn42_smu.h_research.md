# Research: sources/linux/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn42/dcn42_smu.h

## Purpose

This header defines the DCN42 PMFW driver-interface subset and declares the DCN42 SMU helper functions used by the display clock manager. It describes the firmware table layouts for DPM clocks, memory pstates, watermarks, and display idle optimization.

## Important APIs and Data Structures

- `PMFW_DRIVER_IF_VERSION` is set to `7`.
- Clock and watermark types include `DSPCLK_e`, `DisplayClockTable_t`, `WatermarkRowGeneric_t`, `Watermarks_t`, `WM_CLOCK_e`, and watermark constants.
- DPM constants define eight levels for most clock domains and four memory pstate levels.
- `WCK_RATIO_e` and `MemPstateTable_t` describe memory clock ratio and pstate data.
- `DpmClocks_t_dcn42` stores firmware-reported DCFCLK, DISPCLK, DPPCLK, SOCCLK, VCN, VPE, FCLK, voltage, memory pstate, enabled-count, and GFX clock data.
- `struct dcn42_watermarks` and `struct dcn42_smu_dpm_clks` wrap SMU table layouts with the address carrier expected by transfer helpers.
- `union display_idle_optimization_u` packs DF request disable, PHY refclk off, and S0i2-ready flags.
- Function declarations expose PMFW version query, display/DPP/DCF clock setters, deep-sleep DCFCLK, display idle, PHY refclk powerdown, PME workaround, DRAM address setup, DPM/watermark transfers, zstate support, DTBCLK control, TMDS refclk powerdown declaration, and DPREF/DTB clock queries.

## Control Flow

The header has no executable logic. The intended flow is that the clock manager allocates or references a firmware table, provides the table address to SMU via address setters, requests a transfer, and then either consumes the populated table or lets firmware consume the watermark table. Runtime clock functions are synchronous command wrappers implemented in the C file.

## Dependencies

The header includes `os_types.h` and expects consumers to provide `struct clk_mgr_internal`, `enum dcn_zstate_support_state`, and `union large_integer` through the surrounding include context. Like the DCN35 SMU header, it uses the shared `PMFW_DRIVER_IF_H` include guard around interface types, so multi-generation include ordering can suppress this block.

## Integration Points

`dcn42_clk_mgr.c` consumes the DPM and watermark structures when initializing bandwidth parameters and notifying PMFW. `dcn42_smu.c` implements most of the declared functions as DALSMC message transactions. The DPM table layout feeds clock table entries and memory pstate conversion in the clock manager.

## Risks

The firmware ABI must match this exact structure layout and version. There are visible source hygiene issues, including a stray/comment-only "Watermarks" section and a declaration for `dcn42_vbios_smu_enable_48mhz_tmdp_refclk_pwrdwn` that is not defined in the listed C implementation. The shared `PMFW_DRIVER_IF_H` guard can be risky if DCN42 and another generation's SMU header are included together but have different interface versions or layouts.

## Test and Build Signals

Build validation should compile DCN42 SMU and clock-manager files together and confirm every declared helper is either defined or intentionally unused. Runtime validation should show DPM table transfer populating expected enabled counts, memory pstate conversion producing valid bandwidth entries, watermark table transfer accepted by PMFW, and idle/DTB/zstate controls behaving across display on/off transitions.
