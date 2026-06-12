# Research: sources/linux/drivers/iio/common/ms_sensors/Makefile

## Purpose
This Makefile builds the Measurement Specialties common I2C helper object.

## Important APIs/Data Structures
The sole build rule is `obj-$(CONFIG_IIO_MS_SENSORS_I2C) += ms_sensors_i2c.o`.

## Control Flow
kbuild compiles the helper only when selected by a concrete driver.

## Dependencies
It depends on `IIO_MS_SENSORS_I2C` and `ms_sensors_i2c.c`.

## Integration Points
Drivers using `ms_sensors_i2c.h` rely on this object for reset, PROM, ADC conversion, serial, heater, humidity, temperature, and pressure helpers.

## Risks
No object is built unless the hidden symbol is selected. This makes consumer Kconfig coverage important.

## Test/Build Signals
Build representative MS sensor drivers and verify `ms_sensors_i2c.o` links without unresolved namespace symbols.
