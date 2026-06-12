# Research: sources/linux/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn316/dcn316_smu.h

## Purpose
This header defines the DCN316 SMU firmware table ABI and public mailbox wrapper API used by the DCN316 clock manager.

## Important APIs/Data Structures
- DPM constants define eight levels for DCFCLK, DISPCLK, DPPCLK, SOCCLK, VCN, and SOC voltage, plus four DF p-states.
- `WatermarkRowGeneric_t`, `WM_CLOCK_e`, and `struct dcn316_watermarks` define the PMFW watermark table shape.
- `WCK_RATIO_e`, `DfPstateTable_t`, and `DpmClocks_316_t` define clock, voltage, and memory p-state data returned by PMFW.
- `struct dcn316_smu_dpm_clks` binds the DPM table pointer to its GPU MC address.
- `union display_idle_optimization_u` packs display idle optimization flags.
- Public function declarations expose SMU operations for clocks, table transfers, PME, DTBCLK, DPREFCLK, and FCLK.

## Control Flow
The header has no executable flow. Its layouts are filled by PMFW through table-transfer messages and then consumed by `dcn316_clk_mgr.c` to populate bandwidth parameters and watermarks.

## Dependencies
It includes `os_types.h` for integer and platform types. The function declarations rely on visibility of `struct clk_mgr_internal`.

## Integration Points
The DPM and watermark structures are the ABI shared across the display driver and PMFW. `TABLE_WATERMARKS` and `TABLE_DPMCLOCKS` select which table is transferred after the clock manager programs the DRAM address registers.

## Risks
Array size and padding mismatches are firmware ABI risks. Callers must honor enabled-level counts before reading arrays. The header declares `dcn316_smu_request_voltage_via_phyclk()`, but the listed implementation does not define it, so new users should verify link availability first.

## Test/Build Signals
Compilation confirms the ABI declarations match the implementation files. Runtime signals include valid DPM enabled counts, successful table transfers, and correct behavior of clock/idle/DTBCLK wrappers.
