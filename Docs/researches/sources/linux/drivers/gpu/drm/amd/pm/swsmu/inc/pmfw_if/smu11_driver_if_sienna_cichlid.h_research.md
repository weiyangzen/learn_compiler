# Research: sources/linux/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu11_driver_if_sienna_cichlid.h

## Purpose
- Defines the SMU11 driver-to-PMFW ABI for Sienna Cichlid-class discrete AMD GPUs, including `SMU11_DRIVER_IF_VERSION`, `PPTABLE_Sienna_Cichlid_SMU_VERSION`, table IDs, feature bits, and the binary layouts exchanged with firmware.
- Provides the packed power-play table (`PPTable_t`) and external wrapper tables that the Linux `swsmu` driver transfers through SMU table messages.
- Captures clock, voltage, throttling, thermal, fan, memory, XGMI, AVFS, overdrive, watermark, metrics, I2C, ECC, and workload policy contracts in one firmware-facing header.

## Important APIs/Data Structures
- Feature and policy macros include `FEATURE_*_BIT`, `NUM_FEATURES`, DPM level counts, DPM override bits, `FW_DSTATE_*`, throttler bits, workload bits, and `TABLE_*` transfer IDs.
- `PPTable_t` is a packed firmware ABI object with SKU and board sections: infrastructure limits, DPM descriptors and frequency tables, fan control, AVFS model overrides, XGMI, debug overrides, I2C controller configuration, VR mappings, telemetry, GPIO, spread spectrum, memory configuration, and MMHUB padding.
- `PPTable_beige_goby_t` is a closely related board variant table for Beige Goby while retaining the same family of clock, power, fan, AVFS, and board parameters.
- `DriverSmuConfig_t`, `OverDriveTable_t`, `SmuMetrics_t` through `SmuMetrics_V4_t`, `Watermarks_t`, `AvfsDebugTable_t`, `AvfsFuseOverride_t`, `DpmActivityMonitorCoeffInt_t`, and `RlcPaceFlopsPerByteOverride_t` define the main secondary tables transferred after boot.
- I2C types (`I2cControllerConfig_t`, `SwI2cRequest_t`, `SwI2cRequestExternal_t`) and ECC types (`EccInfo_t`, `EccInfoTable_t`) expose board-management and error-reporting sub-interfaces.

## Control Flow
- This header has no executable control flow; it encodes the data path used by the SMU manager when it selects table IDs and transfers driver-owned DRAM buffers to or from PMFW.
- Initialization flow depends on `PPTable_t`: the driver provides or consumes the power-play table, PMFW interprets feature masks and DPM/fan/AVFS sections, and later driver messages can tune individual feature behavior.
- Runtime telemetry flows from PMFW into one of the metrics layouts wrapped by `SmuMetricsExternal_t`; consumers must select the expected revision before interpreting added fields such as throttling percentages, VCN usage, serial number, or SmartShift values.
- Display and memory latency handling flows through `WatermarksExternal_t`; DPM policy tuning flows through `DpmActivityMonitorCoeffIntExternal_t`; user overdrive settings flow through `OverDriveTableExternal_t`.
- The software I2C flow is request-table based: the driver fills a bounded command array, marks read/write and stop/restart bits, then transfers `TABLE_I2C_COMMANDS`.

## Dependencies
- Depends on kernel integer typedefs such as `uint8_t`, `uint16_t`, `uint32_t`, `int16_t`, `int32_t`, and `float` being available before inclusion.
- Depends on the SMU11 Sienna Cichlid PMFW using the same structure packing, padding, enum values, and table IDs.
- Assumes the surrounding `swsmu` ASIC-specific code maps Linux concepts such as power profiles, overdrive, watermarks, and metrics to these exact fields.

## Integration Points
- Included by the AMDGPU SMU11 Sienna Cichlid power-management implementation to size and populate firmware tables.
- Integrates with VBIOS/ATOM-provided power-play data because board and SKU information in `PPTable_t` reflects board design, VR mapping, GPIO, memory, and fan capabilities.
- Exposes public-style metrics and overdrive layouts used by sysfs/debugfs/hwmon paths through higher-level AMDGPU code.
- The `TABLE_*` constants are the contract for `SMC_MSG_TransferTableDram2Smu` and `SMC_MSG_TransferTableSmu2Dram` message arguments.

## Risks
- Binary layout drift is the main risk: field insertion, packing changes, enum renumbering, or padding changes require version coordination with PMFW and can make every following field misinterpreted.
- The header mixes several table revisions and board variants, so callers must choose the correct metrics/table flavor for the firmware and ASIC being driven.
- Units vary across fields: MHz, kHz, watts, milliwatts, amps, milliamps, Celsius, centi-Celsius, SVI VID, mV with fractional bits, Q-format fixed point, and IEEE-float-in-integer encodings all appear.
- Feature, throttler, and workload values are bit positions rather than masks in many cases; treating them inconsistently can enable the wrong feature or report the wrong throttle reason.
- Comments mark MMHUB padding and SMU-internal regions as reserved; reusing them in driver code would break firmware ownership assumptions.

## Test/Build Signals
- Build success verifies that the AMDGPU SMU11 code still sees all expected typedefs, macros, and table names.
- ABI-oriented signals include matching `SMU11_DRIVER_IF_VERSION`, successful PMFW table transfers, nonfailed `TABLE_TRANSFER_*` status, and sane metrics values after boot.
- Runtime regression checks should cover power profile changes, overdrive writes, fan control, display watermark programming, I2C table operations, ECC table reads, XGMI settings, and S3/D3/BACO transitions.
- Because this is a header-only firmware contract, meaningful failures often appear as firmware rejections, incorrect clocks/voltages, nonsensical sensors, or throttling behavior rather than compiler errors.
