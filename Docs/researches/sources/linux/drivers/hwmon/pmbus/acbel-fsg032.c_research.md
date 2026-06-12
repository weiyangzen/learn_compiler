# Research: sources/linux/drivers/hwmon/pmbus/acbel-fsg032.c

## Purpose
This PMBus driver supports AcBel FSG032 power supplies. It verifies manufacturer and model strings, registers standard PMBus hwmon capabilities, and exposes firmware revision through debugfs.

## Important APIs/Data Structures
- `acbel_fsg032_info` describes one PMBus page with voltage, current, power, temperature, fan, and status capabilities.
- `acbel_fsg032_probe()` validates `PMBUS_MFR_ID` as `ACBEL` and `PMBUS_MFR_MODEL` as `FSG032`.
- `acbel_fsg032_debugfs_read()` reads manufacturer command `0xd9` and formats up to three firmware bytes.
- `acbel_debugfs_ops` backs the `fw_version` debugfs file.

## Control Flow
Probe reads manufacturer and model block data, rejects unsupported devices, calls `pmbus_do_probe()`, and then creates `fw_version` in the PMBus debugfs directory if available. The driver binds through I2C ID `acbel_fsg032` or compatible `acbel,fsg032`.

## Dependencies
- Uses I2C SMBus block reads, PMBus core, hwmon sysfs flag definitions, debugfs, and module I2C driver registration.
- Imports the `PMBUS` namespace.

## Integration Points
- Integrates with PMBus core through `pmbus_driver_info` and `pmbus_do_probe()`.
- Adds a device-specific debugfs file under the PMBus debugfs directory.
- Device-tree binding uses `acbel,fsg032`.

## Risks
- String validation assumes the block data contains at least the compared prefix length.
- Firmware debugfs formatting only prints up to three bytes even if the command returns more.
- Probe fails if manufacturer/model reads fail or identify a compatible but differently named variant.

## Test/Build Signals
- Build with `CONFIG_SENSORS_ACBEL_FSG032`.
- Runtime validation should confirm successful probe only on `ACBEL`/`FSG032`, hwmon attributes for the declared PMBus features, and readable `fw_version` debugfs output.
