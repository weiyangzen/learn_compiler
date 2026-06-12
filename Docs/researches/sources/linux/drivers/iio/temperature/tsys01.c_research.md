# Research: sources/linux/drivers/iio/temperature/tsys01.c

## Purpose
This driver supports the Measurement Specialties TSYS01 temperature sensor over I2C. It uses shared `ms_sensors_i2c` helpers to reset the device, read PROM calibration words, perform ADC conversions, validate calibration CRC, and expose processed temperature through IIO.

## Important APIs/Data Structures
- `struct tsys01_dev` stores a generic client pointer, conversion mutex, function pointers for bus operations, and eight PROM words.
- `coeff_mul[]` contains polynomial coefficients used in temperature calculation.
- `tsys01_read_temperature()` performs conversion, trims ADC data, and applies PROM coefficients using 64-bit arithmetic.
- `tsys01_read_prom()` reads and logs all PROM words, then validates them.
- `tsys01_channels[]` exposes one processed IIO temperature channel.

## Control Flow
The I2C probe checks required SMBus capabilities, allocates the IIO device, wires the Measurement Specialties helper callbacks, and calls the common `tsys01_probe()`. That common probe initializes the IIO device, resets the sensor, reads PROM coefficients, then registers the device. A processed temperature read locks conversion, invokes `convert_and_read`, computes milli-Celsius from ADC and PROM values, and returns `IIO_VAL_INT`.

## Dependencies
The file depends on IIO core, I2C SMBus operations, mutexes, and `../common/ms_sensors/ms_sensors_i2c.h`. It imports namespace `IIO_MEAS_SPEC_SENSORS` for the shared helpers. Device matching uses I2C ID `tsys01` and OF compatible `meas,tsys01`.

## Integration Points
This is a thin IIO frontend over the Measurement Specialties common I2C helper layer. It integrates with IIO direct-mode processed temperature reads and logs PROM coefficients during probe for diagnostic use.

## Risks
The CRC helper appears to sum `n_prom[0]` repeatedly rather than each PROM word, so calibration validation deserves scrutiny. Temperature math relies on 64-bit intermediate scaling and can be sensitive to coefficient indexing. The driver has no explicit PM or regulator handling.

## Test/Build Signals
Build must include the common Measurement Specialties helper namespace. Runtime tests should verify reset, PROM read/CRC behavior, processed temperature read, I2C capability failure paths, and OF/I2C matching.
