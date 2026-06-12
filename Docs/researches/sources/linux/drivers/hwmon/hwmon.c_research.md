# Research: sources/linux/drivers/hwmon/hwmon.c

## Purpose

This file implements the hwmon class core. It registers `/sys/class/hwmon`, creates hwmon devices, generates standard sysfs attributes from `struct hwmon_chip_info`, provides devm registration wrappers, integrates selected temperature sensors with thermal zones, supports I2C PEC control, emits notifications, and exports helper APIs to sensor drivers.

## Important APIs/Data Structures

- `struct hwmon_device` is the class-device container with name, label, chip info, generated groups, lock, and thermal-zone data list.
- `struct hwmon_device_attribute` binds a generated sysfs attribute to hwmon ops, sensor type, attribute ID, channel index, and generated name.
- Public exported APIs include `hwmon_device_register_with_info()`, `devm_hwmon_device_register_with_info()`, group-based registration variants, unregister helpers, `hwmon_notify_event()`, `hwmon_lock()`, `hwmon_unlock()`, and name sanitizers.
- Attribute template arrays map hwmon enum attributes to standard sysfs names for chip, temp, in, curr, power, energy, humidity, fan, pwm, and intrusion types.

## Control Flow

- `hwmon_init()` applies a PCI quirk, registers the hwmon class at `subsys_initcall`, and `hwmon_exit()` unregisters it.
- Device registration allocates an ID, allocates `struct hwmon_device`, generates attributes from chip info if provided, merges extra groups, copies a firmware `label`, initializes the device, registers it, and optionally registers thermal-zone and PEC support.
- Generated sysfs show/store functions lock the hwmon device, call driver-provided read/read_string/write callbacks, emit tracepoints, and format results.
- `hwmon_notify_event()` turns a sensor type/attribute/channel into the standard sysfs name, calls `sysfs_notify()`, emits a `KOBJ_CHANGE` uevent, and updates matching thermal zones for temperature notifications.

## Dependencies

- Linux device class, sysfs, IDA, devres, mutex, firmware property, PCI, I2C, thermal, and tracepoint infrastructure.
- Public hwmon type and attribute definitions from `<linux/hwmon.h>`.
- Optional I2C PEC support depends on reachable I2C configuration.

## Integration Points

- Sensor drivers primarily integrate through `devm_hwmon_device_register_with_info()` and provide `struct hwmon_ops` plus channel config masks.
- Device-tree thermal integration is enabled when chip channel zero advertises `HWMON_C_REGISTER_TZ` and temperature inputs are visible.
- I2C clients can gain a parent-device `pec` attribute when the chip config includes `HWMON_C_PEC`.
- Legacy group-based registration remains available but `hwmon_device_register()` warns that it is deprecated.

## Risks

- Attribute generation requires consistency between visibility, read/write callbacks, string attributes, and config masks; mismatches fail registration.
- `hwmon_device_unregister()` frees the class ID only if the device name parses as `hwmon%d`.
- Generated attribute names are capped by `MAX_SYSFS_ATTR_NAME_LENGTH`; new templates must fit.
- Static template tables must stay aligned with hwmon enum values, or generated sysfs names will be wrong.
- Thermal registration only scans generated chip-info devices and only when the first channel info entry is `hwmon_chip`.

## Test/Build Signals

- Build should validate all exported symbols, tracepoint generation, optional I2C/thermal branches, and template array indexes.
- Registration tests should cover invalid names, missing ops, missing read/write callbacks for visible attributes, extra groups, labels, and devm cleanup.
- Runtime tests should verify standard sysfs names, locking around ops callbacks, notifications, uevents, and thermal-zone updates.
- PEC tests should verify parent I2C `pec` attribute creation, writes through optional chip-specific handler, and client flag changes.
