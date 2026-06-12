# Research: sources/linux/drivers/hwmon/pmbus/inspur-ipsps.c

## Purpose
This file implements the PMBus hwmon driver for Inspur Power System power supplies identified as `ipsps1`. It exposes normal PMBus telemetry for one power-supply page and adds vendor-specific sysfs attributes for identity strings, firmware version, and operating mode.

## Important APIs/Data Structures
The key data is `ipsps_info`, a `struct pmbus_driver_info` with one page of VIN, VOUT, IIN, IOUT, PIN, POUT, fan, temperature, and status capabilities. `ipsps_regs` maps `enum ipsps_index` values to vendor registers. `SENSOR_DEVICE_ATTR_*` declarations expose `vendor`, `model`, `part_number`, `serial_number`, `hw_version`, `fw_version`, and writable `mode`.

## Control Flow
`ipsps_probe()` installs `ipsps_pdata` with `PMBUS_SKIP_STATUS_CHECK` and calls `pmbus_do_probe()`. Attribute reads use SMBus block or byte reads. `ipsps_string_show()` trims block strings at `#`; `ipsps_fw_version_show()` requires a six-byte block and formats version fields; `ipsps_mode_show()` maps raw mode bytes to bracketed choices. `ipsps_mode_store()` accepts only `active` and `standby`.

## Dependencies
The driver depends on I2C/SMBus helpers, hwmon sysfs helpers, and the PMBus core in `pmbus.h`. It registers through `module_i2c_driver()` and supports both I2C IDs and OF compatible `inspur,ipsps1`.

## Integration Points
The PMBus core creates standard hwmon attributes from `ipsps_info`; the custom attribute group is attached through `info.groups`. Platform data changes PMBus probing behavior by skipping status checks.

## Risks
String handling assumes vendor blocks contain `#`; if absent, `memscan()` returns the end pointer and writes a NUL at `data[rc]`, which is safe only because the buffer is one byte larger. Mode writes exclude `redundancy` despite showing it. Firmware parsing is strict and returns `-EPROTO` if the block length is not exactly six.

## Test/Build Signals
Build coverage is indicated by successful compilation with PMBus namespace import and hwmon sysfs macros. Runtime signals include correct `ipsps1` binding, standard PMBus telemetry visibility, readable custom identity attributes, and successful `mode` writes for `active` and `standby`.
