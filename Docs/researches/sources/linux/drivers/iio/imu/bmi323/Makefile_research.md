# Research: sources/linux/drivers/iio/imu/bmi323/Makefile

## Purpose

This Makefile maps BMI323 Kconfig symbols to the shared core and bus-specific object files.

## Important APIs/Data Structures

- `obj-$(CONFIG_BMI323) += bmi323_core.o` builds the common driver core.
- `obj-$(CONFIG_BMI323_I2C) += bmi323_i2c.o` builds the I2C wrapper.
- `obj-$(CONFIG_BMI323_SPI) += bmi323_spi.o` builds the SPI wrapper.

## Control Flow

- Kbuild includes each object according to its `CONFIG_BMI323*` symbol.
- Bus frontends rely on symbols exported by the core object.

## Dependencies

- Depends on BMI323 Kconfig selections and parent IIO IMU build integration.
- Bus objects depend on the core object plus regmap transport support.

## Integration Points

- Produces the object composition for BMI323 family support.
- Keeps the same core/bus split pattern as BMI160 and BMI270.

## Risks

- If future Kconfig changes stop selecting `BMI323` from a bus symbol, the bus module can fail at link time.
- Object names must remain synchronized with source filenames and documented module names.

## Test/Build Signals

- Build signal: `CONFIG_BMI323=y/m` compiles `bmi323_core.o`; bus symbols compile `bmi323_i2c.o` or `bmi323_spi.o`.
- Link signal: bus wrappers should resolve core probe/regmap/PM exports from the core object.
