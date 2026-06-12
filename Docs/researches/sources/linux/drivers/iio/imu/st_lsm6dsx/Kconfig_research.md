# Research: sources/linux/drivers/iio/imu/st_lsm6dsx/Kconfig

## Purpose

This Kconfig file defines the ST LSM6DSx six-axis IMU driver family and its I2C, SPI, and I3C transport modules. It documents the supported device names and selects the IIO buffering infrastructure used by the shared core.

## Important APIs/Data Structures

- `CONFIG_IIO_ST_LSM6DSX` builds the shared ST LSM6DSx core module.
- `CONFIG_IIO_ST_LSM6DSX_I2C`, `_SPI`, and `_I3C` build bus-specific wrappers.
- The core selects `IIO_BUFFER`, `IIO_TRIGGERED_BUFFER`, and `IIO_KFIFO_BUF`.
- Transport options select the matching regmap bus backend.

## Control Flow

- Users enable the core if at least one of I2C, SPI, or I3C exists.
- Bus options depend on both their bus subsystem and the core symbol, and default to enabled when dependencies are met.
- Kconfig symbols are consumed by the Makefile to compile core, buffer, sensor-hub, and transport objects.

## Dependencies

- I2C, SPI master, or I3C bus support.
- Regmap backends for selected transports.
- IIO kfifo, buffer, and triggered-buffer support.

## Integration Points

- Help text enumerates supported ST and automotive-compatible IMU names used by the bus match tables.
- The bus options correspond to `st_lsm6dsx_i2c.c`, `st_lsm6dsx_spi.c`, and `st_lsm6dsx_i3c.c`.
- The core module name described in help text is `st_lsm6dsx`.

## Risks

- Enabling the core without a transport compiles reusable code but cannot bind hardware.
- Because transport options default on, broad kernel configs may build more bus modules than a platform needs.
- Supported-device documentation must stay synchronized with match tables and the settings table in the core.

## Test/Build Signals

- Build signal: `CONFIG_IIO_ST_LSM6DSX` should build the composite core module.
- Transport signal: enabling each bus option should build the matching wrapper and select its regmap backend.
- Dependency signal: disabling the core should disable all transport choices.
