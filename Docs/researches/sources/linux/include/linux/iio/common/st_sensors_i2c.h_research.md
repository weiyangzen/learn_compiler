# Research: sources/linux/include/linux/iio/common/st_sensors_i2c.h

## Purpose
This header declares the I2C helper entry points for STMicroelectronics IIO sensor drivers.

## Important APIs/Data Structures
It exposes `st_sensors_i2c_configure(struct iio_dev *indio_dev, struct i2c_client *client)`.

## Control Flow
I2C-specific drivers call the helper during probe to attach I2C/regmap transport details to the IIO device before common ST sensor initialization proceeds.

## Dependencies
It depends on I2C client types and the shared ST sensors core declarations in adjacent headers.

## Integration Points
ST accelerometer, gyroscope, magnetometer, and pressure I2C drivers include this file to avoid duplicating bus setup code.

## Risks
Bus helper behavior must match the register auto-increment and endianness expectations in `st_sensors.h`. Probe failures must unwind shared-core initialization correctly.

## Test/Build Signals
Build ST I2C sensor drivers. Runtime signals include I2C probe, register reads/writes through regmap, WhoAmI verification, and buffered sampling over I2C.
