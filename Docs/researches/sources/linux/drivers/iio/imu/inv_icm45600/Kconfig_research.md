# Research: sources/linux/drivers/iio/imu/inv_icm45600/Kconfig

## Purpose
This Kconfig file defines build options for the ICM-456xx IIO IMU driver family and its I2C, SPI, and I3C transport modules.

## Important APIs/data structures
- `INV_ICM45600` is the hidden common core symbol selected by transports.
- `INV_ICM45600_I2C`, `INV_ICM45600_SPI`, and `INV_ICM45600_I3C` are user-visible tristate transport options.
- The common symbol selects `IIO_BUFFER`, `IIO_KFIFO_BUF`, and `IIO_INV_SENSORS_TIMESTAMP`.
- Transport symbols select the appropriate regmap backend.

## Control flow
There is no runtime control flow. Build configuration selects a transport, which selects the common ICM45600 object. The help text documents the supported chip variants and module names.

## Dependencies
The transport symbols depend on the relevant bus framework: `I2C`, `SPI_MASTER`, or `I3C`. They depend indirectly on the IIO core and timestamp helper through `INV_ICM45600` selections and on `REGMAP_I2C`, `REGMAP_SPI`, or `REGMAP_I3C`.

## Integration points
The file integrates the driver into the kernel configuration tree. Its symbols are consumed by the local Makefile to choose the common object and bus-specific module objects.

## Risks
If a transport forgets to select the common symbol or regmap backend, linking or probe will fail. Help text and supported device lists must remain synchronized with the ID tables in the bus modules. I3C support has a distinct dependency and must not be implied by I2C/SPI builds.

## Test/build signals
Build signals include successful module compilation for `inv-icm45600-i2c`, `inv-icm45600-spi`, and `inv-icm45600-i3c`. Configuration tests should verify that enabling any transport also builds the shared buffer, core, gyro, and accel code.
