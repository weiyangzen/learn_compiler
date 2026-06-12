# Research: sources/linux/drivers/hwmon/lineage-pem.c

## Purpose
`lineage-pem.c` supports Lineage Compact Power Line power entry modules and converters. These devices are nominally PMBus-like but use non-standard commands for monitoring, so the driver implements a custom I2C/hwmon sysfs interface.

## Important APIs and Data Structures
- Command constants cover firmware revision, data string, input string, fan speed, run timer, operation, alarm clearing, and fan speed controls.
- Data-string offsets encode status, alarms, output voltage, current, and temperature; input-string offsets encode input voltage and power; fan offsets encode three fan speeds.
- `struct pem_data` stores the I2C client, dynamic attribute groups, update lock, support flags, cached firmware/data/input/fan blocks, and jiffies timestamp.
- `pem_read_block()` validates SMBus block length and copies exact-size blocks.
- `pem_update_device()` caches block reads for one second and clears info flags after a successful update.
- Sysfs attributes are built with `SENSOR_DEVICE_ATTR*` for voltages, current, power, fans, temperature, alarms, and faults.

## Control Flow
Probe checks SMBus block and write-byte support, allocates state, reads firmware revision to confirm presence, clears info flags, always installs the base alarm/status/temperature group, conditionally probes input-string support, conditionally probes fan-speed support, adds matching optional groups, and registers hwmon with groups.

Each sysfs read calls `pem_update_device()`. If the one-second cache is stale, it reads the main data block, optional input block, optional fan block, clears info flags, and marks the cache valid. Show callbacks then decode booleans from alarm/status bits or convert raw fields: output voltage uses 2.5 mV units, current uses 200 mA units, temperature uses degrees C, input voltage subtracts an offset of 75 V, input power uses MW-style scaling, and fan values use 100 RPM units.

## Dependencies
- I2C SMBus block-data and write-byte support.
- hwmon legacy group registration and `hwmon-sysfs.h`.
- jiffies and mutex-based cache protection.
- Intended topology includes a PCA9541 I2C master selector in front of the PEM.

## Integration Points
- I2C ID and driver name are `lineage_pem`; hwmon name uses `client->name`.
- Optional sysfs groups appear only when the corresponding input/fan data block is readable and nonzero.
- Base alarm attributes are always present even when optional measurement groups are not.
- The driver clears device info flags after refreshing cached data.

## Risks
- Non-standard protocol prevents use of the standard PMBus framework; command interpretation is device-family-specific.
- Input-string length differs across devices; the driver probes 4-byte then 5-byte layouts.
- Block length mismatches or a returned length of `0xff` are treated as I/O errors.
- Clearing info flags on every cache refresh may affect external diagnostics expecting latched state.
- Optional support is detected by nonzero cached data, so zero-valued valid readings during probe could hide a group.

## Test and Build Signals
- Build requires I2C, hwmon, hwmon-sysfs, jiffies, and mutex support.
- Runtime tests should verify firmware probe, one-second caching, optional group detection for 4- and 5-byte input blocks, fan support detection, block-length error handling, alarm bit decoding, and unit conversions.
