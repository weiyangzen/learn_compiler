# Research: sources/linux/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn314/dcn314_smu.h

## Purpose
This header defines the DCN314 SMU-facing data contract for DPM clocks, watermark rows, display-idle optimization bits, and the public SMU message wrapper API.

## Important APIs/Data Structures
- `DpmClocks314_t` carries DCFCLK, DISPCLK, DPPCLK, SOCCLK, VCN clocks, voltage levels, DF p-state entries, enabled-level counts, and graphics clock bounds.
- `DfPstateTable314_t` stores FCLK, memory clock, voltage, and WCK ratio for each memory p-state.
- `struct dcn314_watermarks` wraps a two-dimensional `WatermarkRowGeneric_t` array and SMU padding.
- `struct dcn314_smu_dpm_clks` pairs a `DpmClocks314_t *` with an MC address for SMU-to-DRAM transfer.
- `union display_idle_optimization_u` packs idle bits for DF request disable, PHY refclk off, and S0i2 readiness.
- Function declarations expose all DCN314 SMU operations used by the clock manager.

## Control Flow
The header defines no executable logic. Its structures determine how `dcn314_clk_mgr.c` lays out GPU-visible tables and how `dcn314_smu.c` transfers and interprets those tables.

## Dependencies
It includes `smu13_driver_if_v13_0_4.h`, which supplies generic watermark row definitions, DPM level constants, and table enums used by the DCN314 clock manager.

## Integration Points
The clock manager allocates `DpmClocks314_t` and `struct dcn314_watermarks` in GPU-visible memory, passes their MC addresses to PMFW through SMU messages, and reads the filled DPM table back through these layouts. The public SMU wrappers form the local API boundary between clock-policy code and MP1 mailbox register access.

## Risks
The structure layout is firmware ABI. Any mismatch in array sizes, table IDs, WCK ratio encoding, or padding can corrupt PMFW table transfer. Callers must respect enabled-level counts before indexing arrays. The function declaration for `dcn314_smu_set_zstate_support()` requires the DCN z-state enum to be visible through included clock-manager/core headers.

## Test/Build Signals
Build success verifies compatibility with the SMU driver-interface header and clock-manager declarations. Runtime validation requires successful DPM and watermark table transfers, plausible enabled-level counts, and correct SMU response to idle, z-state, and DTBCLK requests.
