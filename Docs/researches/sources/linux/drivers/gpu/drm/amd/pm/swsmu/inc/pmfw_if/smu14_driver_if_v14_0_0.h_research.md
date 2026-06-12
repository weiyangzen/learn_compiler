# Research: sources/linux/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu14_driver_if_v14_0_0.h

## Purpose
- Defines the compact SMU 14.0.0 APU-style driver interface tables for display clocks, watermarks, custom DPM settings, DPM clocks, metrics, ISP tile selection, workload masks, and table IDs.
- Provides the binary table shapes consumed by `smu_v14_0_0_pmfw.h` and the matching PPSMC message layer.

## Important APIs/Data Structures
- `FloatInIntFormat_t`, `DisplayClockTable_t`, `WatermarkRowGeneric_t`, and `Watermarks_t` describe display/watermark payloads.
- `DpmActivityMonitorCoeffExt_t` and `CustomDpmSettings_t` carry activity monitor tuning for GFX, CCLK, FCLK, and LCLK custom DPM controls.
- `DpmClocks_t` and `DpmClocks_t_v14_0_1` expose enabled clock levels for DCF, DISP, DPP, SOC, VCN, VPE, FCLK, memory pstates, and min/max GFX clocks.
- `SmuMetrics_t` reports filtered CPU/GFX/SOC/VCN/VPE/IPU clocks, activity, power, bandwidth, core residency, throttling residency, and counters.
- `TABLE_*`, `WORKLOAD_PPLIB_*`, `TILE_NUM_e`, and `ISP_TILE_SEL*` define fixed firmware argument namespaces.

## Control Flow
- The header is declarative; the runtime flow is mediated by PPSMC transfer messages that select `TABLE_WATERMARKS`, `TABLE_CUSTOM_DPM`, `TABLE_DPMCLOCKS`, or `TABLE_SMU_METRICS`.
- Display and DAL/VBIOS producers populate watermark and DPM clock tables, while the driver reads metrics and may provide custom DPM coefficients.
- ISP power messages use tile-selection macros to encode which imaging blocks should be powered or clocked.

## Dependencies
- Relies on fixed-width integer types supplied by including C files or parent headers.
- Depends on PMFW and driver agreeing on the number of DPM levels and memory pstate entries.
- Paired with `smu_v14_0_0_pmfw.h` for feature bits and firmware status layout, and with `smu_v14_0_0_ppsmc.h` for message IDs.

## Integration Points
- Included by `smu_v14_0_0_pmfw.h` and expected by SMU 14.0.0 power-management code.
- Table IDs indicate ownership boundaries: BIOS, DAL/VBIOS, driver, tools, and SMF/PMF can all be consumers or producers.
- The metrics table is an integration surface for user-visible telemetry and policy decisions.

## Risks
- `DpmClocks_t` and `DpmClocks_t_v14_0_1` are similar but not identical; selecting the wrong layout would misread VCN0/VCN1 clocks and subsequent fields.
- Watermark units and clock selectors must remain aligned with display firmware expectations.
- Metrics fields use mixed units and filtered values, so interpretation errors can produce misleading telemetry without compile failures.

## Test/Build Signals
- Compile success confirms the dependent SMU 14.0.0 code can include the table definitions.
- Runtime validation should check `TABLE_SMU_METRICS` reads, DPM clock table transfer, watermark programming, VCN/VPE clock reporting, and ISP tile power messages.
- Version or layout mistakes tend to surface as PMFW table transfer failures, impossible telemetry, or display/power-management regressions.
