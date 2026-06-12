# Research: sources/linux/drivers/hwmon/pmbus/pmbus_core.c

## Purpose
This file is the PMBus hwmon framework implementation. It provides page/phase management, SMBus access wrappers, chip-driver callback dispatch, data conversion, sysfs attribute generation, status/fault handling, regulator integration, IRQ handling, PEC support, and debugfs support.

## Important APIs/Data Structures
`struct pmbus_data` holds runtime state: device pointer, locks, current page/phase, flags, cached sensors, status registers, attributes, groups, regulator devices, and debugfs entries. `struct pmbus_sensor`, `pmbus_boolean`, and `pmbus_label` back hwmon sysfs files. Exported APIs include `pmbus_do_probe()`, `pmbus_read_word_data()`, `pmbus_write_word_data()`, `pmbus_set_page()`, `pmbus_clear_faults()`, `pmbus_update_fan()`, and lock helpers.

## Control Flow
Chip drivers call `pmbus_do_probe()`. The core checks SMBus functionality, initializes `pmbus_data`, probes capability/status/write-protect/revision state, invokes chip identify callbacks, validates VOUT mode per page, optionally reads direct coefficients, discovers hwmon attributes from `info->func[]`, registers hwmon groups, registers regulators, sets up SMBALERT IRQs, and initializes debugfs. Runtime sysfs reads lock the device, refresh raw registers through `_pmbus_read_*()`, convert data, and return standard units; writes convert user values back to register encodings.

## Dependencies
The file depends on I2C/SMBus, hwmon, regulator, thermal, debugfs, PMBus platform data, mutexes, and Linux device-managed allocation.

## Integration Points
Device-specific drivers integrate by filling `struct pmbus_driver_info` and returning `-ENODATA` when generic PMBus fallback is allowed. `pmbus.h` exposes the public contract. Optional regulator descriptors use `pmbus_regulator_ops`.

## Risks
Attribute creation is data-driven, so incorrect function bits expose bad sysfs files. Page/phase caching must stay synchronized with hardware. Conversion paths for direct, VID, LINEAR11/16, and IEEE754 must match each driver's format declarations. Fault clearing and write-protect handling can affect live devices.

## Test/Build Signals
Signals include successful module init creating the debugfs root, hwmon registration with nonempty attributes, regulator registration where requested, PEC sysfs creation only when supported, and clean probe failures for unsupported status/VOUT modes.
