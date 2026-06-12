# Research: sources/linux/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu11_driver_if_vangogh.h

## Purpose
- Defines the compact SMU driver interface for Van Gogh APU power-management firmware.
- Provides the table layouts for display watermarks, custom DPM tuning, DPM clock discovery, SMU metrics, workload policy bits, and transfer table IDs used by the APU `swsmu` path.
- Records the interface version (`SMU13_DRIVER_IF_VERSION` value `3`) and documents that any structure change must advance the interface version.

## Important APIs/Data Structures
- `FloatInIntFormat_t` is the fixed/fractional numeric wrapper used by custom DPM monitor coefficients.
- `WatermarkRowGeneric_t`, `WM_CLOCK_e`, and `Watermarks_t` define four watermark ranges for SOC clock and DCF clock, including p-state-change versus memory-retraining watermark types.
- `CUSTOM_DPM_SETTING_e`, `DpmActivityMonitorCoeffExt_t`, and `CustomDpmSettings_t` expose firmware coefficients for GFX, core, FCLK, LCLK, and related activity-monitor controllers.
- `DpmClocks_t` reports DCF, display, DPP, SOC, ISP, VCN, SOC voltage, DF p-state, and min/max GFX clock data with per-domain enabled-level counts.
- `SmuMetrics_legacy_t`, `SmuMetricsTable_t`, and `SmuMetrics_t` carry current and average telemetry including clocks, activities, voltages, currents, power, CPU core/L3 data, temperatures, throttler status, and sample timestamps.
- `TABLE_*`, `WORKLOAD_PPLIB_*`, throttler status bits, and `TILE_NUM_e` are the command arguments and policy constants consumed by callers.

## Control Flow
- This file has no functions; the control flow is table exchange through the SMU message layer.
- During initialization or capability discovery, the driver reads `TABLE_DPMCLOCKS` to fill clock-level data from `DpmClocks_t`.
- Runtime sensor reads transfer `TABLE_SMU_METRICS` from firmware and interpret the nested current/average metrics in `SmuMetrics_t`.
- Display paths transfer `TABLE_WATERMARKS` so PMFW can coordinate SOC/DCF clocks and memory p-state behavior for display requirements.
- Policy tuning flows through `TABLE_CUSTOM_DPM`, while workload bits select the PMFW behavior profile for 3D, video, VR, compute, custom, capped, or uncapped operation.

## Dependencies
- Depends on fixed-width integer typedefs and the surrounding AMDGPU SMU transport code.
- Depends on Van Gogh PMFW using the same APU-specific table sizes: seven display/SOC/ISP levels, five VCN levels, four FCLK p-states, and eight SOC-voltage entries.
- Does not include other project headers directly, so all primitive type availability comes from the includer.

## Integration Points
- Used by the Van Gogh-specific AMDGPU `swsmu` implementation to size buffers, decode metrics, and select SMU table IDs.
- Interfaces with display management through watermark tables and with user-visible sensor paths through `SmuMetrics_t`.
- The ISP tile enum and masks support power-management operations that address ISP sub-blocks by tile.
- BIOS, DAL/VBIOS, tools, and the driver each own different table IDs as noted in the `TABLE_*` comments.

## Risks
- The version macro name says `SMU13_DRIVER_IF_VERSION` inside an SMU11 Van Gogh header; callers must use the local convention rather than assuming naming consistency.
- Metrics have both legacy and newer layouts; interpreting one as the other can misreport core counts, L3 data, or residency fields.
- Clock units and voltage encodings differ by field: clock arrays are MHz, SOC voltage is in the firmware's expected representation, and custom coefficients use fixed/fractional wrappers.
- The table ID namespace is small and firmware-specific; reusing an ID from another ASIC header would transfer the wrong payload.

## Test/Build Signals
- Build success confirms Van Gogh SMU code still references valid structs, table IDs, and workload/throttler constants.
- Runtime signals include valid DPM clock level counts, nonzero and plausible metrics samples, correct display watermark acceptance, and expected response to workload profile changes.
- Sensor regressions should check both instantaneous and average metrics, CPU core/L3 arrays, throttler status bits, and socket power units.
