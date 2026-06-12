# Research: sources/linux/drivers/iio/imu/st_lsm9ds0/Kconfig

## Purpose

This Kconfig file defines support for the ST LSM9DS0/LSM303D accelerometer-magnetometer IMU driver and its I2C/SPI transport wrappers. It builds on the older ST common 3-axis accelerometer and magnetometer framework.

## Important APIs/Data Structures

- `CONFIG_IIO_ST_LSM9DS0` builds the shared core.
- `CONFIG_IIO_ST_LSM9DS0_I2C` builds I2C transport support.
- `CONFIG_IIO_ST_LSM9DS0_SPI` builds SPI transport support.
- The core selects `IIO_ST_ACCEL_3AXIS` and `IIO_ST_MAGN_3AXIS`.
- Transport options select the corresponding ST sensor bus helpers and regmap backends.

## Control Flow

- Users enable the shared core when either I2C or SPI master support is available and conflicting LIS3 legacy drivers are disabled.
- Bus options depend on the core and their bus subsystem, defaulting on when dependencies are present.
- Selected symbols control object inclusion in the sibling Makefile.

## Dependencies

- I2C or SPI master support and SYSFS.
- Exclusion of `SENSORS_LIS3_I2C` and `SENSORS_LIS3_SPI`.
- ST common accelerometer and magnetometer IIO support.
- Regmap backend for the selected bus.

## Integration Points

- The core delegates actual accel/magn behavior to common ST sensor libraries.
- Help text documents that at least one transport interface must be enabled to bind hardware.
- Symbols feed `st_lsm9ds0/Makefile`.

## Risks

- Conflicting legacy LIS3 drivers must remain disabled or the option is unavailable.
- The SPI help text says "I2C interface" for the SPI option, which is a documentation typo.
- Enabling the core alone builds shared code but no bus binding.

## Test/Build Signals

- Build signal: core option should build `st_lsm9ds0`.
- I2C signal: I2C option should also select `IIO_ST_ACCEL_I2C_3AXIS`, `IIO_ST_MAGN_I2C_3AXIS`, and `REGMAP_I2C`.
- SPI signal: SPI option should select SPI ST sensor helpers and `REGMAP_SPI`.
- Dependency signal: enabling legacy LIS3 drivers should block this driver.
