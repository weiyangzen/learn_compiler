# Research: sources/linux/drivers/iio/gyro/Kconfig

## Purpose
This Kconfig menu defines the selectable Industrial I/O digital gyroscope drivers and their bus, buffer, trigger, regmap, and helper-library dependencies.

## Important APIs/Data Structures
- `config ADIS16080`, `ADIS16130`, `ADIS16136`, `ADIS16260`, `ADXRS290`, `ADXRS450`, `BMG160`, `FXAS21002C`, `HID_SENSOR_GYRO_3D`, `MPU3050`, `MPU3050_I2C`, `IIO_ST_GYRO_3AXIS`, bus-specific ST options, and `ITG3200` drive object selection in the Makefile.
- Hidden transport symbols such as `BMG160_I2C`, `BMG160_SPI`, `FXAS21002C_I2C`, `FXAS21002C_SPI`, and `MPU3050` compose shared-core plus bus-wrapper builds.

## Control Flow
There is no runtime control flow. At configuration time, visible driver choices select hidden helper symbols and constrain availability through `depends on`. Those selections determine which objects and composite modules are built.

## Dependencies
SPI-only ADIS/ADXRS drivers depend on `SPI` or `SPI_MASTER`. Regmap-backed split drivers select `REGMAP_I2C` or `REGMAP_SPI` through hidden bus symbols. Buffered drivers select `IIO_BUFFER`, `IIO_TRIGGERED_BUFFER`, HID sensor common code, ADIS library support, or ST sensor support as needed.

## Integration Points
This file is the bridge between user-visible kernel configuration and `drivers/iio/gyro/Makefile`. It also documents module names such as `adxrs290`, `adxrs450`, `bmg160_i2c`, `bmg160_spi`, `fxas21002c_i2c`, `fxas21002c_spi`, `inv-mpu3050-i2c`, `st_gyro_i2c`, and `st_gyro_spi`.

## Risks
Shared-core drivers rely on hidden symbols being selected consistently. Optional buffer support changes object composition for ITG3200 and ST gyro, so build coverage must include both buffered and non-buffered configurations. Bus dependency expressions must remain aligned with the Makefile object names.

## Test/Build Signals
Useful signals are successful `olddefconfig`/`allyesconfig` coverage for SPI-only drivers, I2C-only drivers, mixed I2C/SPI drivers, HID sensor hub builds, ADIS library builds, and configurations with `IIO_BUFFER` disabled to verify conditional buffer paths.
