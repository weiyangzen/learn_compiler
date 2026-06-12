# Research: sources/linux/drivers/iio/gyro/st_gyro_i2c.c

## Purpose
This file provides the I2C transport wrapper for STMicroelectronics three-axis gyroscopes supported by the shared ST gyro core.

## Important APIs/Data Structures
- OF match table maps compatible strings for supported ST gyro variants to device names.
- `st_gyro_i2c_probe()` allocates the IIO device, finds variant settings, initializes I2C transfer functions, and calls `st_gyro_common_probe()`.
- I2C ID table lists supported legacy board names.
- Driver PM uses ST sensor common PM ops.

## Control Flow
Probe resolves the device name/settings from firmware or I2C ID, allocates IIO state, initializes ST sensor data for I2C communication, and delegates initialization to the common core. Module registration is handled by `module_i2c_driver()`.

## Dependencies
The wrapper depends on I2C, IIO core, ST sensors I2C common helpers, and the ST gyro core exported namespace.

## Integration Points
Kconfig `IIO_ST_GYRO_I2C_3AXIS` selects this wrapper and `IIO_ST_SENSORS_I2C`. It shares the same settings table and IIO behavior as the SPI wrapper.

## Risks
Device-name resolution must match entries in `st_gyro_sensors_settings[]`. Transport setup must supply the correct common ST transfer functions before core probe runs.

## Test/Build Signals
Build with `CONFIG_IIO_ST_GYRO_I2C_3AXIS`. Runtime signals include OF/I2C matching for each listed variant, successful ST I2C transfer initialization, common probe success, and readable raw IIO channels.
