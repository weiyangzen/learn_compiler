# Research: sources/linux/drivers/iio/imu/bmi160/Kconfig

## Purpose

This Kconfig file declares build-time configuration symbols for the Bosch BMI160 IMU driver split into a shared core plus I2C and SPI bus frontends. It controls which modules are visible to users and which kernel subsystems are selected.

## Important APIs/Data Structures

- `config BMI160` is an internal tristate selected by bus-specific drivers. It selects `IIO_BUFFER` and `IIO_TRIGGERED_BUFFER` for the shared core.
- `config BMI160_I2C` is the user-visible I2C driver option. It depends on `I2C`, selects `BMI160`, and selects `REGMAP_I2C`.
- `config BMI160_SPI` is the user-visible SPI driver option. It depends on `SPI`, selects `BMI160`, and selects `REGMAP_SPI`.

## Control Flow

- Enabling `BMI160_I2C` causes the build to include the common core and I2C regmap backend.
- Enabling `BMI160_SPI` causes the build to include the common core and SPI regmap backend.
- The shared `BMI160` symbol is not user-prompted; it is activated only through one or both bus transport options.

## Dependencies

- Depends on the IIO buffer and triggered-buffer subsystems for buffered IMU capture.
- Bus options depend on the corresponding kernel bus subsystem and regmap transport implementation.

## Integration Points

- The Makefile consumes these symbols to build `bmi160_core.o`, `bmi160_i2c.o`, and `bmi160_spi.o`.
- Kernel configuration menus expose I2C and SPI choices as separate module names: `bmi160_i2c` and `bmi160_spi`.

## Risks

- Selecting a bus option without the matching bus support is blocked by `depends on`, so integration failures usually come from missing firmware/device-tree enumeration rather than Kconfig alone.
- Because the core is selected by both bus drivers, namespace exports from the core must remain compatible with both modules.

## Test/Build Signals

- Build signal: `CONFIG_BMI160_I2C=m` should produce `bmi160_i2c.ko` and include `bmi160_core.o`; `CONFIG_BMI160_SPI=m` should produce `bmi160_spi.ko`.
- Configuration signal: enabled bus symbols should automatically select `IIO_BUFFER`, `IIO_TRIGGERED_BUFFER`, and the matching regmap backend.
