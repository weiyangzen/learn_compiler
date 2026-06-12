# Research: sources/linux/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn315/dcn315_smu.h

## Purpose
This header defines the DCN315 PMFW data ABI and public SMU wrapper API used by the DCN315 clock manager.

## Important APIs/Data Structures
- DPM constants define four levels for DCFCLK, DISPCLK, DPPCLK, SOCCLK, VCN, SOC voltage, and DF p-state tables.
- `WatermarkRowGeneric_t`, `WM_CLOCK_e`, and `struct dcn315_watermarks` define the SMU watermark table.
- `DfPstateTable_t` and `DpmClocks_315_t` define the clock/voltage table returned by PMFW.
- `struct dcn315_smu_dpm_clks` binds a DPM table pointer to an MC address.
- `union display_idle_optimization_u` packs display-idle optimization bits.
- Function declarations cover clock setting, table transfer, PME, DPREFCLK/DTBCLK queries, and DTBCLK control.

## Control Flow
The header has no runtime control flow. It fixes the memory layouts used by the DCN315 clock manager before and after SMU table transfers and declares the mailbox wrappers implemented by `dcn315_smu.c`.

## Dependencies
It includes `os_types.h` for fixed-width integer and boolean-related platform types. The declarations also rely on clock-manager/core definitions for `struct clk_mgr_internal`.

## Integration Points
The DPM and watermark structures are allocated by `dcn315_clk_mgr.c`, shared with PMFW by MC address, and populated or consumed through the SMU transfer messages. Table IDs `TABLE_WATERMARKS` and `TABLE_DPMCLOCKS` must match firmware expectations.

## Risks
The structure layout is firmware ABI and must remain packed as PMFW expects. Enabled-count fields must be honored by consumers to avoid reading unused array slots. The header declares `dcn315_smu_request_voltage_via_phyclk()`, but the listed implementation file does not define it, so users must not introduce new calls without checking link coverage.

## Test/Build Signals
Successful build validates declarations used by `dcn315_clk_mgr.c` and `dcn315_smu.c`. Runtime validation is based on plausible PMFW DPM table contents, successful watermark transfer, and correct clock/idle behavior from the declared wrappers.
