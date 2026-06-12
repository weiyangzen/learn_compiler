# Research: sources/linux/drivers/iio/imu/bmi270/Makefile

## Purpose

This Makefile connects BMI270 Kconfig symbols to the source objects for the shared core and I2C/SPI transport frontends.

## Important APIs/Data Structures

- `obj-$(CONFIG_BMI270) += bmi270_core.o` builds the common BMI270 implementation.
- `obj-$(CONFIG_BMI270_I2C) += bmi270_i2c.o` builds the I2C frontend.
- `obj-$(CONFIG_BMI270_SPI) += bmi270_spi.o` builds the SPI frontend.

## Control Flow

- Kbuild includes objects according to the resolved `CONFIG_BMI270*` symbols.
- Bus objects depend on `bmi270_core.o` for exported chip info, probe, regmap config, and PM callbacks.

## Dependencies

- Depends on Kconfig selection to ensure the core object is built when a bus wrapper is enabled.
- Integrated by the parent IIO IMU build.

## Integration Points

- Produces module/object composition for the BMI270 family.
- The object names match source files and Kconfig module help text.

## Risks

- If a bus option no longer selects `BMI270`, bus wrapper symbols would fail to link.
- Any future split of BMI260 versus BMI270 core support must preserve the shared object dependencies reflected here.

## Test/Build Signals

- Build signal: `CONFIG_BMI270=y/m` compiles `bmi270_core.o`; bus symbols compile their wrapper objects.
- Link signal: wrappers should resolve `bmi260_chip_info`, `bmi270_chip_info`, `bmi270_core_probe`, and `bmi270_core_pm_ops`.
