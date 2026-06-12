# Research: sources/linux/drivers/iio/imu/st_lsm6dsx/Makefile

## Purpose

This Makefile defines how the ST LSM6DSx IMU driver is built. It combines the shared core, FIFO buffer support, and sensor-hub support into one module, while building I2C, SPI, and I3C wrappers as separate objects.

## Important APIs/Data Structures

- `st_lsm6dsx-y := st_lsm6dsx_core.o st_lsm6dsx_buffer.o st_lsm6dsx_shub.o` defines the composite core module.
- `obj-$(CONFIG_IIO_ST_LSM6DSX) += st_lsm6dsx.o` includes the composite module.
- Transport objects are mapped from `_I2C`, `_SPI`, and `_I3C` config symbols.

## Control Flow

- Kbuild links the core, buffer, and sensor-hub objects into `st_lsm6dsx.o` when the core config is enabled.
- Bus wrappers compile separately and call the exported `st_lsm6dsx_probe()` symbol from the core module.

## Dependencies

- Kconfig symbols from the sibling `Kconfig`.
- Exported namespace `IIO_LSM6DSX` from the core and namespace imports in transport modules.
- The shared header `st_lsm6dsx.h` binds the composite objects together.

## Integration Points

- The composite layout means FIFO and sensor-hub helpers are always available to the core when `IIO_ST_LSM6DSX` is built.
- Parent IIO IMU build logic enters this subdirectory based on the selected symbols.

## Risks

- Transport modules require the composite core module; packaging or module autoload must make both available.
- Since sensor-hub support is always linked into the core, unused code is present even on platforms without external hub devices.

## Test/Build Signals

- Build signal: `st_lsm6dsx.o` should include core, buffer, and shub object code.
- Link signal: transport modules should resolve `st_lsm6dsx_probe` and `st_lsm6dsx_pm_ops`.
- Namespace signal: bus modules must import `IIO_LSM6DSX`.
