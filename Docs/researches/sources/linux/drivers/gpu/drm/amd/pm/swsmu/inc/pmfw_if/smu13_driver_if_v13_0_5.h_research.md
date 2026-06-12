# Research: sources/linux/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu13_driver_if_v13_0_5.h

## Purpose
- Defines a minimal SMU13.0.5 firmware interface focused on APU watermarks, DPM clocks, basic metrics, throttler bits, and table IDs.
- Declares `SMU13_0_5_DRIVER_IF_VERSION` as `5`.
- Provides a smaller ABI than SMU13.0.4 and Yellow Carp, with four DPM levels for the key domains.

## Important APIs/Data Structures
- `THROTTLER_STATUS_BIT_*` constants define the status-bit mapping for SPL, FPPT, SPPT, thermal, TDC, PROCHOT, and EDC throttling.
- `WatermarkRowGeneric_t`, `WM_CLOCK_e`, and `Watermarks_t` describe four SOC/DCF watermark ranges.
- `DfPstateTable_t` describes each DF p-state by FCLK, memory clock, and voltage.
- `SmuMetrics_t` is a compact telemetry table with GFX/SOC/VCN/memory clocks, GFX/UVD activity, two rail voltage/current/power arrays, GFX/SOC temperatures, throttler status, and socket power.
- `DpmClocks_t` reports four levels each for DCF, display, DPP, SOC, VCN, SOC voltage, and DF p-states plus enabled-level counts and min/max GFX clock.
- `TABLE_*` constants identify BIOS, watermarks, custom DPM, DPM clocks, momentary PM, modern standby, and metrics tables.

## Control Flow
- This header is table-only and contains no executable logic.
- Initialization and capability reporting read `TABLE_DPMCLOCKS` into `DpmClocks_t`.
- Display paths write `TABLE_WATERMARKS` to PMFW.
- Runtime sensor reads transfer `TABLE_SMU_METRICS` and decode the compact `SmuMetrics_t`.
- Additional firmware/tool interactions use `TABLE_MOMENTARY_PM` and `TABLE_MODERN_STDBY`.

## Dependencies
- Depends on fixed-width integer types supplied by the includer.
- Depends on SMU13.0.5 PMFW expecting four-entry DPM arrays and the compact metrics layout.
- Depends on the surrounding ASIC-specific `swsmu` code for all table transfer and policy control.

## Integration Points
- Used by SMU13.0.5 AMDGPU power-management code to expose clocks, sensors, watermarks, and firmware table IDs.
- Interfaces with display through watermark ranges and with user sensor paths through the metrics table.
- BIOS, DAL/VBIOS, driver, and tools have distinct table ownership documented by the table comments.

## Risks
- This header lacks custom DPM coefficient structures even though `TABLE_CUSTOM_DPM` is defined; callers must know whether that table is valid for this firmware.
- Compared with neighboring headers, many arrays are only four elements; shared code that assumes eight levels can read past the ABI object.
- The metrics table is compact and omits CPU core/L3, filtered averages, PMF limits, and infrastructure fields present on related APUs.
- Unit handling remains important: socket power is documented as milliwatts, while similar fields in older headers may be watts.

## Test/Build Signals
- Build success confirms the SMU13.0.5 backend can compile against the minimal definitions.
- Runtime checks should validate clock-level counts, watermark programming, metrics decoding, throttler bit reporting, and modern-standby table access.
- Boundary tests should ensure higher-level code respects the four-level DPM array sizes.
