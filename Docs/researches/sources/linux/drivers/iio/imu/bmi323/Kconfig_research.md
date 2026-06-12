# Research: sources/linux/drivers/iio/imu/bmi323/Kconfig

## Purpose

This Kconfig file declares build options for the Bosch BMI323 IIO IMU driver split into a shared core and I2C/SPI bus frontends.

## Important APIs/Data Structures

- `config BMI323` is the shared internal core symbol and selects `IIO_BUFFER` plus `IIO_TRIGGERED_BUFFER`.
- `config BMI323_I2C` is the user-visible I2C driver option. It depends on `I2C`, selects `BMI323`, and selects `REGMAP_I2C`.
- `config BMI323_SPI` is the user-visible SPI driver option. It depends on `SPI`, selects `BMI323`, and selects `REGMAP_SPI`.

## Control Flow

- Enabling the I2C option builds the shared BMI323 core and the I2C frontend.
- Enabling the SPI option builds the shared BMI323 core and the SPI frontend.
- The core symbol is activated indirectly by selected bus frontends.

## Dependencies

- Depends on IIO buffer infrastructure and triggered-buffer support.
- Bus options depend on corresponding kernel bus subsystems and regmap transports.

## Integration Points

- The BMI323 Makefile maps these symbols to `bmi323_core.o`, `bmi323_i2c.o`, and `bmi323_spi.o`.
- Help text documents module names `bmi323_i2c` and `bmi323_spi`.

## Risks

- Like the other Bosch IMU splits, bus modules require the shared core to be selected or they will not link.
- Kconfig does not expose separate feature toggles for FIFO/events, so all core BMI323 IIO functionality is built when the core is selected.

## Test/Build Signals

- Build signal: enabling either bus symbol should select the core and the relevant regmap backend.
- Configuration signal: BMI323 support should imply IIO buffered capture support through selected symbols.
