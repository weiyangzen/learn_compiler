# Research: sources/linux/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu13_driver_if_yellow_carp.h

## Purpose
- Defines the SMU13 Yellow Carp APU firmware interface for display watermarks, custom DPM settings, DPM clock discovery, metrics, workload policy, and table IDs.
- Declares `SMU13_YELLOW_CARP_DRIVER_IF_VERSION` as `4` and requires version updates when structures change.
- Serves as the baseline APU-style SMU13 interface that later compact and expanded APU headers resemble.

## Important APIs/Data Structures
- `FloatInIntFormat_t`, `DpmActivityMonitorCoeffExt_t`, and `CustomDpmSettings_t` describe fixed/fractional DPM controller tuning for GFX, CPU, FCLK, and LCLK-related policy.
- `WatermarkRowGeneric_t`, `WM_CLOCK_e`, and `Watermarks_t` define SOC/DCF watermark ranges with p-state-change and retraining types.
- `DfPstateTable_t` records FCLK, memory clock, voltage, and `WckRatio` for DF p-states.
- `DpmClocks_t` reports DCF, display, DPP, SOC, VCN V/D clocks, SOC voltages, DF p-states, enabled counts, and min/max GFX clock.
- `SmuMetrics_t` reports GFX/SOC/VCN/memory clocks, GFX/UVD activity, rail voltage/current/power, CPU core power/frequency/temperature, L3 telemetry, GFX/SOC temperature, throttler status, socket/STAPM/APU/dGPU power, TDC/EDC values, infrastructure max frequency, skin temperature, and device state.
- `TABLE_*`, `WORKLOAD_PPLIB_*`, and `THROTTLER_STATUS_BIT_*` provide firmware table and policy constants.

## Control Flow
- This header contains no functions; callers move the declared tables through PMFW table-transfer messages.
- Driver capability discovery reads `TABLE_DPMCLOCKS` and interprets `DpmClocks_t`.
- Display code writes `TABLE_WATERMARKS` for SOC/DCF requirements.
- Runtime sensors read `TABLE_SMU_METRICS`, and custom activity-monitor tuning uses `TABLE_CUSTOM_DPM`.
- `TABLE_INFRASTRUCTURE_LIMITS` reserves an additional firmware table beyond the older SMU12-style table set.

## Dependencies
- Depends on fixed-width integer types provided by the including source.
- Depends on Yellow Carp PMFW using SVI3 VID conventions and the eight-level APU clock table dimensions.
- Depends on the higher-level AMDGPU SMU code for message transfer, workload profile selection, and unit conversion.

## Integration Points
- Used by the Yellow Carp `swsmu` backend for power-management clock tables, metrics, watermarks, workload settings, and custom DPM controls.
- Integrates with display management through the watermark table and with user-facing sensor paths through `SmuMetrics_t`.
- Coordinates with VBIOS/DAL and tools through table IDs whose comments identify the intended caller.

## Risks
- The layout is close to SMU13.0.4 but lacks the later filtered-average and PMF-specific metrics fields; decoding with the wrong revision will shift data.
- Power units differ across fields: `CurrentSocketPower`, `ApuPower`, and `dGpuPower` are milliwatts, while STAPM limits are watts.
- `NumDispClkLevelsEnabled` applies to both display and DPP clocks; callers that treat them independently may expose unsupported levels.
- Watermark `MinMclk` and `MaxMclk` must match firmware memory-clock expectations even though the clock selector enum only names SOC and DCF clocks.

## Test/Build Signals
- Build success validates Yellow Carp SMU code against expected typedefs, macros, and table IDs.
- Runtime validation should cover DPM clock-table reads, display watermark programming, metrics conversion, workload profile changes, custom DPM table writes, and infrastructure-limit table handling.
- Sensor tests should compare GFX/SOC/CPU/L3 temperatures, rail telemetry, TDC/EDC values, and throttler bits against known-good firmware output.
