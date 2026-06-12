# Research: sources/linux/drivers/iio/imu/bmi160/Makefile

## Purpose

This Makefile maps BMI160 Kconfig symbols to object files for the shared core and bus-specific frontend modules.

## Important APIs/Data Structures

- `obj-$(CONFIG_BMI160) += bmi160_core.o` builds the common BMI160 implementation.
- `obj-$(CONFIG_BMI160_I2C) += bmi160_i2c.o` builds the I2C transport wrapper.
- `obj-$(CONFIG_BMI160_SPI) += bmi160_spi.o` builds the SPI transport wrapper.

## Control Flow

- Kbuild evaluates each `CONFIG_*` symbol and includes the matching object in the driver build.
- The bus frontend objects call exported symbols from `bmi160_core.o`, so the core symbol is selected by Kconfig whenever a bus symbol is enabled.

## Dependencies

- Depends on the BMI160 Kconfig file to select the correct symbols and on the surrounding kernel IIO Makefiles to descend into this directory.
- Bus wrappers depend on core exports and regmap transport support selected by Kconfig.

## Integration Points

- Integrated by the parent IIO IMU Makefile.
- Produces separate module objects for I2C and SPI when built as modules, while sharing one core object.

## Risks

- If Kconfig stops selecting `BMI160` for a bus option, the bus module would fail to link against core symbols.
- Object naming must stay aligned with module names documented in Kconfig help text.

## Test/Build Signals

- Build signal: enabling the core or either bus option should compile the listed object without additional source selection.
- Link signal: bus objects should resolve `bmi160_core_probe`, `bmi160_regmap_config`, and `bmi160_core_pm_ops` from the core object.
