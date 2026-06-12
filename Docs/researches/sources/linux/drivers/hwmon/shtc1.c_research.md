# Research: sources/linux/drivers/hwmon/shtc1.c

## Purpose

This file implements an I2C hwmon driver for Sensirion SHTC1, SHTW1, and SHTC3 humidity and temperature sensors. It exposes current temperature and relative humidity through sysfs.

## Important APIs and Data Structures

`struct shtc1_data` holds the I2C client, update mutex, cached temperature and humidity, selected measurement command, nonblocking wait time, platform/OF setup flags, and chip type. The command tables encode high precision and low precision, blocking and nonblocking measurement commands. `shtc1_update_values()` performs the raw I2C command and response transaction, while `shtc1_update_client()` manages the 100 ms cache and fixed-point conversions.

## Control Flow

Probe requires plain I2C support, reads and validates the ID register against the selected chip family, allocates state, applies default high precision nonblocking operation, optionally overrides settings from OF properties or platform data, selects the command sequence, initializes the mutex, and registers the hwmon group. Sysfs reads call `shtc1_update_client()`, which refreshes when the cache is invalid or older than `HZ / 10`, then converts the first and second returned words to millidegrees Celsius and millipercent humidity.

## Dependencies

The driver depends on the I2C core, hwmon sysfs group registration, mutexes, jiffies, delay helpers, OF properties, and `linux/platform_data/shtc1.h`.

## Integration Points

I2C IDs are `shtc1`, `shtw1`, and `shtc3`; OF compatibles are `sensirion,shtc1`, `sensirion,shtw1`, and `sensirion,shtc3`. Sysfs integration consists of `temp1_input` and `humidity1_input`.

## Risks

The driver does not validate CRC bytes in the six-byte measurement response, so corrupted reads may be accepted. The ID match data path assumes a valid chip value from the bus match. Nonblocking wait times are fixed per chip and precision, so slow buses or marginal devices can return read errors. `sprintf()` is used rather than `sysfs_emit()`, matching older style but worth noting.

## Test and Build Signals

Build requires I2C and hwmon. Tests should cover all three ID paths, ID mismatch rejection, blocking and nonblocking command selection, OF properties `sensirion,blocking-io` and `sensirion,low-precision`, cache expiration, conversion math, and handling of partial I2C sends or receives.
