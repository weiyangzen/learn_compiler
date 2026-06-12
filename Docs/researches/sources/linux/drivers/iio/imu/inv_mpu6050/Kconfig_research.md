# Research: sources/linux/drivers/iio/imu/inv_mpu6050/Kconfig

## Purpose
This Kconfig file defines build options for the MPU6050-family IIO driver, including the shared core and I2C/SPI transport modules.

## Important APIs/data structures
- `INV_MPU6050_IIO` is the hidden common symbol for the core driver.
- `INV_MPU6050_I2C` selects I2C transport, I2C mux support, common core, and `REGMAP_I2C`.
- `INV_MPU6050_SPI` selects SPI transport, common core, and `REGMAP_SPI`.
- The common symbol selects IIO buffer, triggered buffer, and timestamp support.

## Control flow
There is no runtime flow. The user-visible transport options select the shared implementation and required subsystem support. Help text documents supported MPU, ICM, and IAM variants and module names.

## Dependencies
The I2C option depends on `I2C`; the SPI option depends on `SPI_MASTER`. Both depend indirectly on IIO and regmap infrastructure through their selects.

## Integration points
The local Makefile consumes these symbols to build `inv-mpu6050.o`, `inv-mpu6050-i2c.o`, and `inv-mpu6050-spi.o`. The I2C option selects `I2C_MUX` because the driver can expose the chip auxiliary bus.

## Risks
Supported-device text must stay synchronized with I2C/SPI ID tables. Forgetting `I2C_MUX` would break auxiliary bus support. The common core is hidden, so all usable transport configs must select it.

## Test/build signals
Build validation includes enabling I2C and SPI independently and confirming the common object and transport modules link. Config dependency tests should verify that I2C mux and triggered buffer support are automatically selected where needed.
