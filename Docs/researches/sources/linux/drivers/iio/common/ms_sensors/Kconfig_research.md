# Research: sources/linux/drivers/iio/common/ms_sensors/Kconfig

## Purpose
This Kconfig file defines the hidden Measurement Specialties I2C common helper symbol.

## Important APIs/Data Structures
The only symbol is `IIO_MS_SENSORS_I2C`, a tristate without prompt. It is intended for selection by concrete Measurement Specialties sensor drivers.

## Control Flow
Kconfig does not show a user-facing option here; consumers select it to pull in common I2C routines.

## Dependencies
No explicit dependencies are declared in this file, so consumer drivers must ensure I2C and related requirements are satisfied.

## Integration Points
Concrete humidity/temperature/pressure drivers use this symbol to build `ms_sensors_i2c.o` and link against exported helper functions.

## Risks
The hidden symbol can be omitted by consumers, causing unresolved exports. Missing explicit I2C dependency here pushes responsibility to selecting drivers.

## Test/Build Signals
Build all Measurement Specialties consumer drivers and confirm the helper object is included and symbols resolve.
