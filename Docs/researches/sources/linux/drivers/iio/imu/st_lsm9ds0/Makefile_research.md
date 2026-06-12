# Research: sources/linux/drivers/iio/imu/st_lsm9ds0/Makefile

## Purpose

This Makefile maps LSM9DS0 Kconfig symbols to the shared core and I2C/SPI transport objects. The core is a small composite module containing `st_lsm9ds0_core.o`.

## Important APIs/Data Structures

- `obj-$(CONFIG_IIO_ST_LSM9DS0) += st_lsm9ds0.o` builds the shared module.
- `st_lsm9ds0-y := st_lsm9ds0_core.o` defines the composite core contents.
- I2C and SPI config symbols include `st_lsm9ds0_i2c.o` and `st_lsm9ds0_spi.o`.

## Control Flow

- Kbuild links the core object into `st_lsm9ds0.o`.
- Bus wrappers are built independently and call the core's exported probe helper.

## Dependencies

- Kconfig symbols from the sibling `Kconfig`.
- Common ST sensor modules selected by Kconfig.
- Exported namespace `IIO_ST_SENSORS` used by the core and imported by transports.

## Integration Points

- The bus wrappers share the same core probe logic and common ST accel/magn libraries.
- Parent IIO IMU build logic includes this directory based on selected symbols.

## Risks

- Transport modules require the shared core and common ST sensor modules at link/load time.
- The core has no additional object split, so future shared functionality would need Makefile updates.

## Test/Build Signals

- Build signal: enabling the core compiles `st_lsm9ds0_core.o` into `st_lsm9ds0.o`.
- Link signal: I2C/SPI objects should resolve `st_lsm9ds0_probe`.
- Module signal: selected bus wrappers should build as separate transport modules.
