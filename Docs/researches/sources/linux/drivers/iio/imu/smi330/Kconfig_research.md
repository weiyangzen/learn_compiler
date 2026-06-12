# Research: sources/linux/drivers/iio/imu/smi330/Kconfig

## Purpose

This Kconfig file defines build-time options for the Bosch SMI330 IMU driver family. It separates the shared core from I2C and SPI transport modules while selecting the IIO buffer and regmap support needed by each layer.

## Important APIs/Data Structures

- `CONFIG_SMI330` builds the shared Bosch SMI330 IMU core.
- `CONFIG_SMI330_I2C` builds the I2C transport wrapper and selects `REGMAP`.
- `CONFIG_SMI330_SPI` builds the SPI transport wrapper and selects `REGMAP`.
- The core option selects `IIO_BUFFER`, `IIO_TRIGGER`, and `IIO_TRIGGERED_BUFFER`.

## Control Flow

- Users first enable `SMI330`; then they enable at least one transport matching their bus.
- The I2C option depends on `I2C && SMI330` and defaults to enabled when both are available.
- The SPI option depends on `SPI && SMI330` and also defaults to enabled when both are available.
- Selected symbols drive Makefile object inclusion for `smi330_core.o`, `smi330_i2c.o`, and `smi330_spi.o`.

## Dependencies

- IIO buffering and triggered-buffer infrastructure for the core.
- IIO trigger infrastructure for data-ready support.
- I2C or SPI core support for transport modules.
- Regmap support selected by each bus option.

## Integration Points

- Included from the broader IIO IMU Kconfig hierarchy.
- The generated config symbols are consumed by `sources/linux/drivers/iio/imu/smi330/Makefile`.
- Module naming described in help text maps to `smi330_core`, `smi330_i2c`, and `smi330_spi`.

## Risks

- Enabling only the core without a transport compiles reusable code but does not bind hardware.
- The SPI dependency uses `SPI` rather than `SPI_MASTER`; this follows the file but may differ from some nearby driver conventions.
- Since both bus options default on when dependencies are present, builds may include unused transport modules.

## Test/Build Signals

- Build signal: `CONFIG_SMI330=m` should emit the core module.
- I2C signal: `CONFIG_SMI330_I2C=m` should emit `smi330_i2c.ko`.
- SPI signal: `CONFIG_SMI330_SPI=m` should emit `smi330_spi.ko`.
- Dependency signal: disabling `SMI330` should prevent either transport option from being built.
