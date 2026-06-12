# Research: sources/linux/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu11_driver_if_navi10.h

## Purpose

`smu11_driver_if_navi10.h` defines the Navi10/Navi1x SMU11 driver-to-firmware table ABI. It describes DPM level counts, feature bits, throttler bits, firmware D-state masks, I2C table formats, clock and power enums, the packed Navi PP table, overdrive and metrics structures, watermark tables, AVFS/debug tables, activity monitor coefficients, workload bits, table IDs, and UCLK switch constants.

## Important APIs and Data Structures

- Version and sizing macros include `PPTABLE_NV10_SMU_VERSION`, clock-domain DPM counts for GFXCLK, SOCCLK, DCLK, VCLK, DCEFCLK, PHYCLK, DISPCLK, PIXCLK, UCLK, MP clocks, and PCIe link levels.
- Feature bits cover DPM, GFX pacing, memory voltage scaling, deep sleep, GFXOFF, BACO, media and USB power gating, clock gating, throttlers, AC/DC, fan/thermal, GFX DCS, LED display, spread spectrum, out-of-band monitoring, MMHUB/ATHUB power gating, and spare bits.
- `OutOfBandMonitor_t` defines the SMBUS/OOB monitoring register-space payload with thermal, power, status, and energy fields.
- I2C structures `I2cControllerConfig_t`, `SwI2cCmd_t`, and `SwI2cRequest_t` define firmware-mediated I2C controller configuration and command requests.
- `PPTable_t` is the packed power-play table, including AC/DC power limits, current and thermal limits, D-state masks, ULV, voltage/loadline settings, DPM descriptors and frequency tables, memory voltage tables, PCIe link DPM, GFX clock settings, fan control, AVFS/BTC data, total power config, APCC, temperature-dependent VMIN, board/I2C/SVI2/GPIO/LED/spread-spectrum parameters, and MMHUB padding.
- `OverDriveTable_t` defines user-tunable GFX/UCLK/fan/temperature overdrive parameters.
- Multiple metrics layouts are present: legacy and newer NV10 forms, legacy and newer NV12 forms, and `SmuMetrics_NV1X_t` as a union over those variants.
- `Watermarks_t`, AVFS debug/fuse override tables, and `DpmActivityMonitorCoeffInt_t` define additional transferred table payloads.
- `TABLE_*` macros assign table transfer IDs for PPTABLE, WATERMARKS, AVFS, PMSTATUSLOG, SMU metrics, DriverSmuConfig, activity monitor coefficients, OverDrive, I2C commands, and PACE.

## Control Flow

The header has no executable code. Navi backend code uses these definitions to size table buffers, populate PP and overdrive tables, convert common workload/profile/clock requests to firmware-specific IDs, transfer tables via SMC messages, and parse runtime metrics. The metrics union allows backend code to select a layout based on ASIC or firmware variant before exporting common metrics.

Watermark and activity monitor structures are uploaded in response to display and workload changes. Overdrive data is read, modified, and restored around user controls and resume paths. I2C request tables are used when the backend needs firmware-mediated regulator or sensor communication.

## Dependencies

The file depends on fixed-width integer types, `float` fields for AVFS debug tables and PACE overrides, and packed layout for `PPTable_t`. It pairs with Navi SMC message definitions elsewhere and common SMU table/mapping helpers from `amdgpu_smu.h`.

## Integration Points

`amdgpu_smu.c` selects the Navi10 backend for MP1 IP versions `11.0.0`, `11.0.5`, and `11.0.9`, and several common code paths include Navi-specific exceptions for custom PP table upload and DPM disablement. The backend consumes this header for table initialization, metrics reads, watermark uploads, overdrive sysfs handling, power/fan/thermal limits, feature mapping, and clock DPM reporting.

## Risks

This is a firmware ABI header, so packed layout, array sizes, table IDs, and units must stay synchronized with PMFW. Navi has several closely related metrics layouts; choosing the wrong one can corrupt exported readings or misread energy accumulators and PCIe fields. AC/DC power limits, fan controls, voltage tables, and overdrive fields have safety implications if units or bounds are mishandled.

Feature bit definitions are not interchangeable with Arcturus or Aldebaran. Several comments mention version updates in other headers when structures change, so ABI changes must be coordinated beyond this file. Fields labeled as padding or internal MMHUB padding should remain untouched by driver logic.

## Test and Build Signals

Compile signals include Navi backend references resolving for PP table, overdrive, watermarks, AVFS, metrics, and table IDs. Runtime signals include successful PP table and watermark transfers, correct sysfs clock level output, working GFXOFF/BACO/media power-gating features, plausible metrics across NV10/NV12 variants, overdrive read/edit/restore behavior, and no firmware table transfer failures.
