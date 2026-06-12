# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/inc/smu11_driver_if.h

## Purpose

`smu11_driver_if.h` defines the SMU11 host/firmware driver-interface ABI. It contains DPM level counts, feature masks, throttler/workload bits, clock/voltage enums, I2C controller descriptions, the packed `PPTable_t`, telemetry/config/overdrive/metrics/watermark/AVFS/activity tables, and SMU table IDs.

## Important APIs/data structures

- DPM count and max macros cover GFXCLK, VCLK, DCLK, ECLK, MP0CLK, SOCCLK, UCLK, FCLK, DCEFCLK, display clocks, link levels, and XGMI levels.
- `FEATURE_*_BIT` and `FEATURE_*_MASK` macros define a 64-feature surface including DPM domains, deep sleep, PPT/TDC/thermal, fan control, GFXOFF, XGMI, and ECC.
- Override, I2C, VR mapping, PSI, throttler status, workload, and XGMI state macros define policy and status bitfields.
- Enums describe I2C ports/names/throttlers/protocols/speeds, PP clocks, power sources, voltage modes, AVFS voltage types, and watermark clocks.
- Small math/config structures include `I2cControllerConfig_t`, `QuadraticInt_t`, `LinearInt_t`, `DroopInt_t`, and `DpmDescriptor_t`.
- `PPTable_t` is the central packed power-play table. It contains power/current/thermal limits, ULV settings, voltage ranges, DPM descriptors and frequency tables, display/link/XGMI tables, fan controls, AVFS equations, telemetry mappings, GPIO/LED/spread-spectrum fields, I2C controller config, and reserved/MMHub padding.
- Other tables include `DriverSmuConfig_t`, `OverDriveTable_t`, `SmuMetrics_t`, `Watermarks_t`, `AvfsDebugTable_t`, `AvfsFuseOverride_t`, and `DpmActivityMonitorCoeffInt_t`.
- Table IDs range from `TABLE_PPTABLE` through `TABLE_OVERDRIVE`, with `TABLE_COUNT` of `10`.

## Control flow

There are no functions. The driver populates or reads these structures through SMU table-transfer commands. `PPTable_t` is provided to firmware for boot/runtime power policy. `SmuMetrics_t` is read back for live telemetry. `OverDriveTable_t`, watermark, AVFS, driver config, and activity monitor tables are written or read according to their table IDs.

## Dependencies

The file depends on fixed-width integer types and uses `#pragma pack(push, 1)` for `PPTable_t`, preserving firmware ABI layout. Some structures outside the packed block rely on explicit padding fields for alignment. The header is standalone within the subset but is intended to be included by SMU11 power-management code.

## Integration points

This is the primary SMU11 integration contract for hardware-manager and SMU-manager code. It connects PPTable parsing, power-limit configuration, fan and thermal policy, AVFS fuse handling, overdrive sysfs controls, GPU metrics reporting, display watermarks, XGMI policy, I2C sensor/VR access, and DPM activity tuning to firmware table transfers.

## Risks

This is a large firmware ABI surface; adding, removing, or reordering fields can break firmware communication. The file contains repeated-looking fields such as duplicated `FreqTablePhyclk` in `PPTable_t` and duplicated `GfxActivityLpfTau` in `DriverSmuConfig_t`; these should be treated as ABI facts unless proven otherwise. Feature masks for bits 32 and above use `1ULL`, while lower masks use `1`; callers should store masks in 64-bit fields. Units vary across tables, including MHz, RPM, PWM, degrees, current, voltage, and fixed-point equations.

## Test/build signals

Build signals include successful compilation of SMU11 code and no structure-size mismatches where consumers assert table sizes. Runtime signals include driver-interface version compatibility, successful PPTable/watermark/metrics/overdrive transfers, plausible `SmuMetrics_t` telemetry, fan and thermal behavior matching table limits, and SMU acceptance of feature/workload/XGMI changes.
