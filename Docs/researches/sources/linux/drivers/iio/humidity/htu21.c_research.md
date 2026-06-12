# Research: sources/linux/drivers/iio/humidity/htu21.c

## Purpose
This I2C IIO driver supports Measurement Specialties HTU21 humidity/temperature sensors and the humidity portion of MS8607 sensors using common Measurement Specialties helper routines.

## Important APIs/Data Structures
- `struct ms_ht_dev` from `ms_sensors_i2c.h` stores client, lock, and resolution index.
- `htu21_samp_freq` maps resolution settings to sampling frequencies.
- `htu21_channels` exposes temperature and humidity processed channels; `ms8607_channels` exposes humidity only.
- IIO attributes expose sampling-frequency availability, battery-low, and heater-enable controls.

## Control Flow
Probe checks required I2C functionality, allocates the IIO device, selects channel set based on I2C ID driver data, resets the sensor, reads/logs the serial number, and registers the device. Processed reads call common helpers for temperature or humidity. Sampling-frequency writes map requested value to a resolution index and write it under lock.

## Dependencies
Uses I2C SMBus/block support, IIO sysfs, and common helper functions from `../common/ms_sensors/ms_sensors_i2c.h` in namespace `IIO_MEAS_SPEC_SENSORS`.

## Integration Points
Matches I2C IDs `htu21` and `ms8607-humidity` plus corresponding OF compatibles. The common helper library owns conversion formulas, reset, serial, heater, and battery-low operations.

## Risks
MS8607 intentionally omits temperature from this humidity-part driver. Sampling frequency is coupled to resolution through a fixed four-entry table. Correctness depends heavily on the common helper library not visible in this work item.

## Test/Build Signals
Build requires `CONFIG_HTU21` and `IIO_MS_SENSORS_I2C`. Runtime signals include I2C capability check, reset success, serial read success, and IIO registration.
