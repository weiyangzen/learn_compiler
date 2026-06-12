# Research: sources/linux/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn35/dcn35_smu.h

## Purpose

This header defines the DCN35 PMFW driver interface subset used by the display clock manager and declares the DCN35 SMU helper functions. It supplies table layouts for watermarks, DPM clocks, memory pstates, display idle optimization, and the firmware table identifiers used by SMU table transfers.

## Important APIs and Data Structures

- `PMFW_DRIVER_IF_VERSION` is set to `4` for this interface block.
- `DSPCLK_e`, `DisplayClockTable_t`, `WatermarkRowGeneric_t`, `Watermarks_t`, `WM_CLOCK_e`, and watermark constants define the display watermark contract.
- DPM level constants set array lengths for DCFCLK, DISPCLK, DPPCLK, SOCCLK, VCN, VPE, FCLK, voltage, and memory pstate tables.
- `MemPstateTable_t` stores UCLK, memory clock, voltage, and WCK ratio.
- `DpmClocks_t_dcn35` and `DpmClocks_t_dcn351` describe firmware-provided clock tables; the DCN351 variant splits VCN clocks into VCN0/VCN1 arrays and enabled counts.
- `struct dcn35_watermarks`, `struct dcn35_smu_dpm_clks`, and `struct dcn351_smu_dpm_clks` wrap SMU table contents and GPU addresses for transfer.
- `union display_idle_optimization_u` packs display idle flags such as DF request disable, PHY reference clock off, and S0i2 ready.
- Function declarations expose SMU version, clock setters/getters, table transfer, power-management, DTBCLK, IPS, and host-router bandwidth operations.

## Control Flow

The header has no executable flow, but it defines the data flow between driver memory and PMFW. A clock manager allocates a table, fills or clears it, provides high/low DRAM address halves to firmware, and invokes the corresponding transfer function. Clock setters and power-state functions are declared here and implemented by the C file as message transactions.

## Dependencies

The header includes `os_types.h` and relies on externally visible types such as `struct clk_mgr_internal`, `enum dcn_zstate_support_state`, and `union large_integer` being available to consumers through the surrounding clock-manager include graph. The `PMFW_DRIVER_IF_H` guard means these interface definitions are shared-sensitive: if another PMFW interface header is included first, these definitions may be skipped.

## Integration Points

The DPM and watermark structures are consumed by DCN35 clock-manager code when populating bandwidth parameters and notifying SMU. The function declarations are implemented in `dcn35_smu.c` and called from the clock manager during display mode changes, low-power transitions, and firmware table synchronization.

## Risks

The interface is a firmware ABI: structure layout, table IDs, array lengths, and version must match PMFW exactly. The header includes a TODO on `display_idle_optimization`, indicating at least part of the interface was taken from another generation and may require confirmation. The shared `PMFW_DRIVER_IF_H` guard can hide this block if multiple generation-specific SMU headers are included in one translation unit, which is safe only when the layouts are intentionally compatible.

## Test and Build Signals

Build signals are successful compilation of consumers that include this header alongside other SMU generation headers without type redefinition conflicts. Runtime validation is indirect: DPM table reads should populate expected level counts, watermark table transfers should be accepted by SMU, and idle/Z-state controls should produce stable display-off and resume behavior.
