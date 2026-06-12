# Research: sources/linux/drivers/hwmon/menf21bmc_hwmon.c

## Purpose
`menf21bmc_hwmon.c` is a platform hwmon driver for the MEN 14F021P00 BMC. It exposes five monitored board voltages with input, min, max, and label sysfs attributes.

## Important APIs/Data Structures
- `struct menf21bmc_hwmon` stores cached validity, parent I2C client, update timestamp, and arrays for input/min/max voltages.
- `input_names` maps the five voltage indexes to labels.
- `menf21bmc_hwmon_update()` refreshes input voltage cache once per second.
- `menf21bmc_hwmon_get_volt_limits()` reads min/max limits at probe time.
- Static `SENSOR_DEVICE_ATTR_RO` entries define all sysfs files.

## Control Flow
Probe gets the parent I2C client from the platform device parent, allocates data, reads voltage limits, then registers a hwmon device with explicit attribute groups. Input reads call the update function, which reads all current voltages when stale. Min/max and label reads return probe-time cached values or static names.

## Dependencies
The driver depends on a parent I2C BMC device, platform bus, hwmon, hwmon sysfs helpers, jiffies, and SMBus word reads. It registers as platform driver `menf21bmc_hwmon`.

## Integration Points
This is a child platform device of the MEN BMC I2C client and does not bind directly through an I2C ID. It uses legacy group-based hwmon registration instead of `hwmon_chip_info`.

## Risks
There is no mutex around cached voltage input refresh. Min/max limits are read only once during probe and will not reflect later BMC changes. Raw word values are emitted without byte swapping or scaling in this file, so userspace must match the BMC protocol expectations.

## Test/Build Signals
Build with platform, I2C, and hwmon. Runtime tests should validate all five labels and input/min/max files, probe failure when limit reads fail, one-second input cache refresh, and correct interpretation of SMBus word endianness on target hardware.
