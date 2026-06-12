# Research: sources/linux/drivers/iio/imu/Kconfig

## Purpose
This Kconfig menu declares IIO inertial measurement unit driver options and shared ADIS library options for SPI/I2C IMU families.

## Important APIs/Data Structures
- User-visible configs include `ADIS16400`, `ADIS16460`, `ADIS16475`, `ADIS16480`, `ADIS16550`, `FXOS8700_I2C`, `FXOS8700_SPI`, `KMX61`, and `SMI240`.
- Hidden/shared configs include `FXOS8700`, `IIO_ADIS_LIB`, and `IIO_ADIS_LIB_BUFFER`.
- The file sources subdirectory Kconfigs for BMI, BNO055, InvenSense, SMI330, and ST IMU families.

## Control Flow
Selecting ADIS device drivers pulls in `IIO_ADIS_LIB` and conditionally `IIO_ADIS_LIB_BUFFER` when IIO buffers are enabled. Bus-specific entries select shared cores such as `FXOS8700`. The menu groups IMU drivers and then defines the common ADIS library options.

## Dependencies
Depends on bus/framework symbols such as `SPI`, `I2C`, `REGMAP_SPI`, `REGMAP_I2C`, `IIO_BUFFER`, `IIO_TRIGGERED_BUFFER`, and CRC helpers for some drivers.

## Integration Points
Feeds `drivers/iio/imu/Makefile` object selection and the sourced subdirectory build graphs. ADIS library options connect device drivers to `adis.o`, `adis_trigger.o`, and `adis_buffer.o`.

## Risks
Conditional ADIS buffer selection means buffer code coverage depends on global `IIO_BUFFER`. The menu sources multiple subtrees, so ordering and dependencies must stay coherent as drivers are added.

## Test/Build Signals
Allmodconfig and targeted ADIS builds should verify that selected drivers pull in the common library and optional buffer helpers without unresolved symbols.
