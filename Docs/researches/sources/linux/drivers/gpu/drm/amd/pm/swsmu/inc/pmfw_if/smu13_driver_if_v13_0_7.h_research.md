# Research: sources/linux/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu13_driver_if_v13_0_7.h

## Purpose
- Defines the SMU13.0.7 driver-to-PMFW ABI for a discrete GPU power-management interface closely related to SMU13.0.0.
- Provides versioned layouts for power-play tables, board tables, metrics, watermarks, overdrive, AVFS, driver configuration, I2C, ECC, workload policy, and host interrupt contexts.
- Declares `SMU13_0_7_DRIVER_IF_VERSION` and `PPTABLE_VERSION`, which must match compatible PMFW expectations.

## Important APIs/Data Structures
- Feature and control macros include `FEATURE_*_BIT`, `ALLOWED_FEATURE_CTRL_*`, `DEBUG_OVERRIDE_*`, `THROTTLER_*`, `FW_DSTATE_*`, memory-temperature read bits, workload bits, table transfer status, `TABLE_*`, and IH context IDs.
- `SkuTable_t` describes firmware policy and tuning: feature masks, power/current/thermal limits, SmartShift, FIT, DPM descriptors and frequency tables, GFXOFF/DCS/GPO, UCLK/FCLK/PCIe, fan policy, AVFS data, boot values, driver-reported clocks, message limits, overdrive limits, total board power coefficients, and reserved padding.
- `BoardTable_t` describes board wiring: I2C controllers, SVI2/SVI3 mappings, telemetry scaling, GPIO and LED pins, spread spectrum, memory configuration, UMC flags, BACO delays, and board spares.
- `PPTable_t` is a packed aggregate of `SkuTable_t` and `BoardTable_t`.
- `OverDriveTable_t`, `OverDriveLimits_t`, `DriverSmuConfig_t`, `DriverInfoTable_t`, `SmuMetrics_t`, `Watermarks_t`, `AvfsDebugTable_t`, `DpmActivityMonitorCoeffInt_t`, `SwI2cRequestExternal_t`, and `EccInfoTable_t` define runtime table payloads.
- `PP_OD_POWER_FEATURE_e` appears in this version to identify overdrive power features alongside the broader OD feature bit macros.

## Control Flow
- The header is declarative; the AMDGPU SMU backend performs all runtime transfers and message sequencing.
- Initialization transfers `TABLE_PPTABLE` or `TABLE_COMBO_PPTABLE`; PMFW then interprets SKU and board policy to control clocks, voltages, fan behavior, power limits, and low-power states.
- Runtime reads use `TABLE_SMU_METRICS`, `TABLE_ECCINFO`, and `TABLE_AVFS_PSM_DEBUG`; runtime writes use tables such as `TABLE_OVERDRIVE`, `TABLE_DRIVER_SMU_CONFIG`, `TABLE_DRIVER_INFO`, and `TABLE_ACTIVITY_MONITOR_COEFF`.
- Display integration uses `TABLE_WATERMARKS` with SOC/DCF clock ranges and flags for normal ranges, dummy p-states, and MALL.
- PMFW-to-driver notifications use `IH_INTERRUPT_ID_TO_DRIVER` plus context IDs for BACO, AC/DC, audio, thermal throttling, and fan abnormal/recovery events.

## Dependencies
- Depends on fixed-width integer types, `float`, and packed-struct behavior.
- Depends on SMU13.0.7 PMFW using these exact enum values, table IDs, padding rules, and version constants.
- Depends on higher-level AMDGPU code to map user policy, VBIOS board data, display requirements, and sensor conversions into this ABI.

## Integration Points
- Included by the SMU13.0.7 AMDGPU power-management backend for all PMFW table exchanges.
- Integrates with VBIOS/board data through `SkuTable_t` and `BoardTable_t`.
- Provides the layouts behind hwmon/sysfs/debugfs-style readings for power, clocks, temperatures, fan, throttling, and overdrive.
- Interfaces with DCN display policy through watermarks and with RAS/diagnostic paths through ECC and AVFS debug tables.

## Risks
- The file is similar to SMU13.0.0 but not identical; small differences in version, feature spares, overdrive definitions, SVI telemetry structures, and table fields can cause subtle ABI bugs if shared code assumes equality.
- Binary layout stability is critical because `PPTable_t` is packed and consumed by firmware.
- Units and numeric formats vary heavily, including Q-format fields, mV(Q2), fixed-point scalars, IEEE-float-in-integer values, watts, milliwatts, MHz, kHz, Celsius, and centi-Celsius.
- Feature masks span 64 bits; expressions using 32-bit shifts must be audited when enabling high-numbered features.
- Interrupt context IDs are firmware ABI values, so changing or reusing them would misroute PMFW notifications.

## Test/Build Signals
- Build success confirms the SMU13.0.7 backend sees all expected constants and structure names.
- Strong runtime signals include successful PPTABLE transfer, sane metrics and watermarks, accepted overdrive table changes, valid driver-info/config exchange, correct ECC/AVFS table reads, and expected IH notifications.
- Regression coverage should include AC/DC, BACO, fan abnormal/recovery, thermal throttling, memory-temperature paths, DPM changes, and overdrive boundary validation.
