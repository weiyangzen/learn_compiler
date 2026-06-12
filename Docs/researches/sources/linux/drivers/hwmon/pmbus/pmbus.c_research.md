# Research: sources/linux/drivers/hwmon/pmbus/pmbus.c

## Purpose
This file is the generic PMBus hwmon driver for devices that do not need a dedicated chip driver. It discovers page count, VOUT format, sensor groups, and status registers, then delegates runtime behavior to the PMBus core.

## Important APIs/Data Structures
`struct pmbus_device_info` stores default page count and platform flags. `pmbus_find_sensor_groups()` probes common PMBus registers and fills `info->func[]`. `pmbus_identify()` is installed as the driver-info identify callback. Several `pmbus_info_*` constants describe one-page, auto-page, skip-status, and read-status-after-failed-check profiles.

## Control Flow
`pmbus_probe()` allocates a fresh `pmbus_driver_info`, derives flags and pages from I2C match data, installs `pmbus_identify()`, assigns platform data, and calls `pmbus_do_probe()`. If pages are unspecified, identify probes the PAGE command to infer page count. It then inspects `VOUT_MODE`, rejects direct-mode generic devices, and probes common sensor/status registers.

## Dependencies
The generic driver depends on the PMBus core helper API, Linux I2C match data, module infrastructure, and platform flags declared in `<linux/pmbus.h>`.

## Integration Points
The I2C id table maps many power modules and controllers to generic profiles. All actual sysfs creation, conversion, fault handling, and debugfs registration happen in `pmbus_core.c`.

## Risks
Generic direct-mode support is intentionally rejected because coefficient discovery is not trusted without chip-specific validation. Register probing can have side effects on fragile devices, mitigated only by per-id flags.

## Test/Build Signals
Build signal is the generic PMBus module. Runtime success is a detected page count, accepted VOUT mode, nonempty `func[]`, and hwmon registration. Devices with skip/status flags should be tested for probe robustness.
