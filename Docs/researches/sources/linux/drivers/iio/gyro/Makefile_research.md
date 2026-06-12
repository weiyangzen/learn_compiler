# Research: sources/linux/drivers/iio/gyro/Makefile

## Purpose
This Makefile maps gyroscope Kconfig symbols to built objects and composite modules for Industrial I/O gyro drivers.

## Important APIs/Data Structures
- `obj-$(CONFIG_...) += ...` lines select single-object modules for ADIS, ADXRS, HID, bus wrappers, SSP, and ST bus drivers.
- `mpu3050-objs := mpu3050-core.o mpu3050-i2c.o` composes the MPU3050 module.
- `itg3200-y` and `itg3200-$(CONFIG_IIO_BUFFER)` conditionally compose ITG3200 core plus buffer support.
- `st_gyro-y` and `st_gyro-$(CONFIG_IIO_BUFFER)` conditionally compose ST gyro core plus buffer support.

## Control Flow
There is no runtime control flow. Build-time symbol evaluation determines which `.o` files are compiled and whether multi-object modules include optional buffer helpers.

## Dependencies
The Makefile depends on symbol definitions from `drivers/iio/gyro/Kconfig`, plus external symbols such as `CONFIG_IIO_SSP_SENSORS_COMMONS` and `CONFIG_IIO_BUFFER`.

## Integration Points
It integrates shared-core/bus-wrapper designs: BMG160 and FXAS21002C build core and transport objects separately, MPU3050 is currently one composite module with I2C included, and ST gyro has separate core, optional buffer, and I2C/SPI interface modules.

## Risks
Mismatch between Kconfig hidden symbols and Makefile object names can create unresolved symbols or missing modules. Conditional buffer objects must track exported declarations in local headers, especially for ST and ITG3200.

## Test/Build Signals
Build signals include successful module builds for each visible Kconfig option, `CONFIG_IIO_BUFFER=y` and `CONFIG_IIO_BUFFER=n` coverage for ITG3200/ST gyro, and modpost validation of exported shared-core symbols used by bus wrappers.
