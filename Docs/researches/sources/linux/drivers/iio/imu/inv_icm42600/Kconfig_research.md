# Research: sources/linux/drivers/iio/imu/inv_icm42600/Kconfig

## Purpose
This Kconfig file defines build options for the InvenSense ICM-426xx shared IIO core and its I2C and SPI transports.

## Important APIs/Data Structures
- `INV_ICM42600` is a hidden tristate that selects `IIO_BUFFER` and `IIO_INV_SENSORS_TIMESTAMP`.
- `INV_ICM42600_I2C` enables the I2C transport, depends on `I2C`, selects the shared core and `REGMAP_I2C`.
- `INV_ICM42600_SPI` enables the SPI transport, depends on `SPI_MASTER`, selects the shared core and `REGMAP_SPI`.

## Control Flow
There is no runtime control flow. Kconfig determines which module objects are built and ensures required IIO buffer, timestamp, and regmap infrastructure is enabled.

## Dependencies
- I2C support requires the I2C subsystem.
- SPI support requires SPI master support.
- Both transports require the shared core and InvenSense timestamp helper.

## Integration Points
- The local Makefile maps these symbols to `inv-icm42600.o`, `inv-icm42600-i2c.o`, and `inv-icm42600-spi.o`.
- Help text documents module names `inv-icm42600-i2c` and `inv-icm42600-spi`.

## Risks
- The hidden core is only selected by transports; enabling only the core from menuconfig is not intended.
- Missing timestamp-helper selection would break FIFO timestamp reconstruction.

## Test/Build Signals
- Build matrix should cover I2C-only, SPI-only, and both transports as modules or built-ins.
- Kconfig resolution should select `IIO_BUFFER`, `IIO_INV_SENSORS_TIMESTAMP`, and the proper regmap backend automatically.
