# Research: sources/linux/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu13_driver_if_v13_0_0.h

## Purpose
- Defines the SMU13.0.0 driver-to-PMFW ABI for a large discrete GPU power-management interface.
- Provides versioned firmware table layouts for power-play data, board data, metrics, overdrive, watermarks, AVFS, driver configuration, activity monitoring, I2C, ECC, SmartShift, and interrupts.
- Declares `SMU13_0_0_DRIVER_IF_VERSION` and `PPTABLE_VERSION`, which gate compatibility between the Linux driver and matching PMFW.

## Important APIs/Data Structures
- `FEATURE_*_BIT`, `ALLOWED_FEATURE_CTRL_*`, `DEBUG_OVERRIDE_*`, `THROTTLER_*`, `FW_DSTATE_*`, workload bits, and `TABLE_*` macros define the bit-level and table-transfer namespace.
- `SkuTable_t` describes firmware-tuned SKU policy: feature enablement, power/current/thermal limits, FIT/SmartShift inputs, DPM descriptors, frequency tables, GFXOFF/DCS/GPO tuning, UCLK/FCLK/PCIe settings, fan policy, AVFS fuse overrides, boot values, message limits, overdrive limits, and debug options.
- `BoardTable_t` describes board wiring and electrical properties: I2C controllers, SVI2/SVI3 VR mapping, telemetry scaling, GPIOs, LED pins, spread spectrum, memory width, UMC flags, BACO delays, and reserved padding.
- `PPTable_t` packs `SkuTable_t` and `BoardTable_t` as the top-level power-play payload.
- `OverDriveTable_t`, `OverDriveLimits_t`, `DriverSmuConfig_t`, `DriverInfoTable_t`, `SmuMetrics_t`, `Watermarks_t`, `AvfsDebugTable_t`, `DpmActivityMonitorCoeffInt_t`, `SwI2cRequestExternal_t`, and `EccInfoTable_t` define secondary payloads.
- Enumerations such as `PPCLK_e`, `PPT_THROTTLER_e`, `TEMP_e`, `TDC_THROTTLER_e`, `MEM_VENDOR_e`, `BOARD_GPIO_TYPE_e`, `POWER_SOURCE_e`, and `CUSTOMER_VARIANT_e` index arrays and policy choices throughout the tables.

## Control Flow
- No code runs in this header; it describes the control data moved by SMU messages.
- Firmware initialization consumes `TABLE_PPTABLE` or `TABLE_COMBO_PPTABLE`, after which feature masks and DPM descriptors govern PMFW-controlled clock, voltage, fan, and power behavior.
- User and driver policy changes move through `TABLE_OVERDRIVE`, `TABLE_DRIVER_SMU_CONFIG`, `TABLE_DRIVER_INFO`, `TABLE_ACTIVITY_MONITOR_COEFF`, and workload bit selections.
- Runtime observability reads `TABLE_SMU_METRICS`, `TABLE_WATERMARKS`, `TABLE_AVFS_PSM_DEBUG`, and `TABLE_ECCINFO` depending on the subsystem.
- Interrupt handling is identified by `IH_INTERRUPT_ID_TO_DRIVER` and context IDs for BACO, AC/DC, audio power state, thermal throttling, fan abnormal, and fan recovery notifications.

## Dependencies
- Depends on fixed-width integer types, `float`, and compiler support for packed structs around `PPTable_t`.
- Depends on PMFW and VBIOS/board data following the exact versioned ABI, including reserved padding and array dimensions.
- Depends on higher-level AMDGPU `swsmu` code for message sequencing, table buffer allocation, end-user policy validation, and sensor conversion.

## Integration Points
- Integrated by the SMU13.0.0 AMDGPU power-management backend for firmware table transfers and sensor/policy exposure.
- Interfaces with VBIOS-derived power-play data because `SkuTable_t` and `BoardTable_t` encode board-specific power, memory, VR, GPIO, fan, and spread-spectrum information.
- Connects to display code through watermark tables and DCN clock domains.
- Connects to hwmon/sysfs/debugfs style consumers through metrics, overdrive, fan, power, and throttling fields.

## Risks
- This is a dense binary ABI; any field-order, packing, enum, or macro mismatch can silently corrupt firmware interpretation.
- Several fields use non-obvious units and encodings: Q-format fixed point, mV with fractional bits, IEEE float stored in integers, centi-Celsius, MHz/kHz, watts/milliwatts, and vendor-specific SVI encodings.
- `ALLOWED_FEATURE_CTRL_SCPM` uses `1 << FEATURE_*` style expressions, so 64-bit feature masks require care when bits can exceed 31.
- SMU13.0.0 and SMU13.0.7 are very similar but not identical; copying field offsets between them can miss version-specific additions or removals.
- Board table values are tied to physical VR/GPIO/memory wiring, so firmware acceptance does not necessarily prove the table is electrically correct.

## Test/Build Signals
- Build success shows the SMU13.0.0 driver can compile against the expected names and sizes, but it is only a weak ABI signal.
- Strong runtime signals include successful table transfers, matching driver/PPTABLE versions, valid metrics, stable clocks/voltages, accepted overdrive limits, correct fan behavior, and sensible watermark programming.
- Regression coverage should include AC/DC transitions, BACO, thermal throttling interrupts, overdrive writes, memory temperature paths, SmartShift where applicable, and ECC/AVFS debug table reads.
