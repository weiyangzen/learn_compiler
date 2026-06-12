# Research: sources/linux/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu13_driver_if_v13_0_4.h

## Purpose
- Defines the SMU13.0.4 APU-oriented firmware interface for watermarks, custom DPM settings, clock discovery, PMF limits, metrics, workload bits, ISP tiles, and table IDs.
- Declares `SMU13_0_4_DRIVER_IF_VERSION` and carries the versioning rule that structure changes must increment the interface version.
- Extends the Yellow Carp-style layout with richer metrics fields and PMF infrastructure-limit support.

## Important APIs/Data Structures
- `WatermarkRowGeneric_t`, `WM_CLOCK_e`, and `Watermarks_t` describe four watermark ranges for SOC and DCF clocks with p-state or retraining classification.
- `CUSTOM_DPM_SETTING_e`, `DpmActivityMonitorCoeffExt_t`, and `CustomDpmSettings_t` define per-domain activity-monitor tuning.
- `DfPstateTable_t` adds FCLK, memory clock, voltage, and `WckRatio` for DF p-states.
- `DpmClocks_t` reports DCF, DISP, DPP, SOC, VCN V/D clocks, SOC voltages, DF p-states, enabled-level counts, and min/max GFX clock.
- `SmuMetrics_t` reports APU clocks, activities, rail telemetry, CPU/L3 data, temperatures, throttler status, socket/STAPM/APU/dGPU power, TDC/EDC, infrastructure max frequencies, skin/device state, filtered averages, DRAM bandwidth, and a metrics counter.
- `PmfInfo_t` exposes platform-management-framework limits for STAPM and fast/slow PPT ranges; `TILE_NUM_e` and tile masks identify ISP power tiles.

## Control Flow
- The header is declarative; callers exchange the defined tables through SMU table-transfer messages.
- Driver clock-level discovery reads `TABLE_DPMCLOCKS` and decodes `DpmClocks_t`.
- Display and memory state coordination writes `TABLE_WATERMARKS`.
- Runtime monitoring reads `TABLE_SMU_METRICS`; PMF reads or writes `TABLE_INFRASTRUCTURE_LIMITS` using `PmfInfo_t`.
- Workload policy selection uses `WORKLOAD_PPLIB_*` bits, and custom activity monitoring uses `TABLE_CUSTOM_DPM`.

## Dependencies
- Depends on fixed-width integer types provided by the includer.
- Depends on SMU13.0.4 PMFW using SVI3 VID conventions, eight clock/voltage levels for most domains, and four DF p-states.
- Depends on platform firmware/PMF code for meaningful use of `TABLE_INFRASTRUCTURE_LIMITS`.

## Integration Points
- Used by the SMU13.0.4 AMDGPU APU backend for metrics, clock tables, display watermark programming, custom DPM policy, and PMF limit exchange.
- Integrates with display through DCF/SOC watermarks and with ISP power-gating through tile selection and status masks.
- Feeds user-visible sensors for CPU/GFX/SOC temperatures, power, clocks, throttling, and filtered averages.

## Risks
- Metrics are significantly larger than Yellow Carp and include filtered values; reusing older decode code would truncate or misread fields.
- `TABLE_SMU_METRICS` is noted as called by both driver and PMF, so table ownership and update cadence need coordination.
- Power units vary inside `SmuMetrics_t`: some fields are watts while APU/dGPU/current socket fields are documented as milliwatts.
- Tile masks are hardware-status bit encodings, not simple tile IDs; mixing them with `TILE_SEL_*` selection masks can target the wrong ISP block.

## Test/Build Signals
- Build success validates the SMU13.0.4 backend references all expected table names and constants.
- Runtime validation should check DPM clock reads, PMF infrastructure-limit table exchange, metrics decoding including filtered averages, display watermark acceptance, ISP tile power status handling, and workload policy changes.
- Unit tests or instrumentation around sensor conversion are valuable because many failures show up as plausible but wrong units.
