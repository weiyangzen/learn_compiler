# Research: sources/linux/drivers/iio/imu/bmi270/Kconfig

## Purpose

This Kconfig file declares the Bosch BMI270/BMI260 IIO IMU driver configuration split into a common core and separate I2C/SPI transport modules.

## Important APIs/Data Structures

- `config BMI270` is the internal shared core symbol. It selects `IIO_BUFFER` and `IIO_TRIGGERED_BUFFER`.
- `config BMI270_I2C` is the user-visible I2C option. It depends on `I2C`, selects `BMI270`, and selects `REGMAP_I2C`.
- `config BMI270_SPI` is the user-visible SPI option. It depends on `SPI`, selects `BMI270`, and selects `REGMAP_SPI`.

## Control Flow

- Enabling the I2C option builds the common BMI270 core plus the I2C wrapper.
- Enabling the SPI option builds the common BMI270 core plus the SPI wrapper.
- The internal core symbol is selected automatically by either bus option.

## Dependencies

- Depends on IIO buffer and triggered-buffer infrastructure selected by the core symbol.
- Bus-specific symbols depend on their respective kernel bus and regmap transport subsystems.

## Integration Points

- The BMI270 Makefile maps these symbols to `bmi270_core.o`, `bmi270_i2c.o`, and `bmi270_spi.o`.
- Help text documents module names `bmi270_i2c` and `bmi270_spi`.

## Risks

- The core uses firmware loading for BMI260/BMI270 init data, but this Kconfig file does not explicitly select firmware-loader support; kernel configurations must still provide it where required.
- Bus wrappers rely on core namespace exports when built as modules.

## Test/Build Signals

- Build signal: enabling `CONFIG_BMI270_I2C` or `CONFIG_BMI270_SPI` should automatically build the core and select the matching regmap backend.
- Configuration signal: generated kernel config should include `IIO_BUFFER` and `IIO_TRIGGERED_BUFFER` when BMI270 support is enabled.
