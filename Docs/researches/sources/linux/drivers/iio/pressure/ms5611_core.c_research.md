# Research: sources/linux/drivers/iio/pressure/ms5611_core.c

## Purpose
This file is the shared IIO core for MS5611 and MS5607 pressure/temperature sensors. It handles oversampling attributes, PROM CRC validation, compensation formulas, direct reads, triggered buffers, regulators, and IIO registration.

## Important APIs/Data Structures
`ms5611_avail_pressure_osr[]` and `ms5611_avail_temp_osr[]` define command/delay/rate choices. `ms5611_prom_is_valid()` implements the PROM CRC check. `ms5611_temp_and_pressure_compensate()` and `ms5607_temp_and_pressure_compensate()` implement variant-specific second-order compensation. IIO channels expose processed pressure and temperature and an oversampling ratio attribute.

## Control Flow
The common probe initializes mutexes and OSR defaults, enables power if configured by the core path, resets the device via bus callback, reads all PROM words, validates CRC, chooses the compensation callback by device type, sets up triggered buffering, and registers the IIO device. Direct and buffered reads call the bus `read_adc_temp_and_pressure()` callback, then apply compensation under the state mutex.

## Dependencies
The core depends on `ms5611.h`, IIO buffer/trigger helpers, regulator consumers, delay APIs, and transport callbacks from I2C or SPI wrappers.

## Integration Points
`ms5611_i2c.c` and `ms5611_spi.c` provide reset, PROM, and ADC access. User space consumes processed pressure in kPa and temperature in milli-degrees through the IIO ABI plus oversampling-ratio controls.

## Risks
PROM CRC failure aborts probe, so any bus-endianness or read issue appears as `-ENODEV`. Compensation relies on 64-bit intermediate math and variant selection from id `driver_data`. Oversampling changes alter conversion sleep durations and may expose timeout-like behavior on slow buses.

## Test/Build Signals
Build with IIO triggered buffer support and each transport enabled. Runtime tests should validate PROM CRC pass/fail, processed pressure/temp reads, all oversampling settings, triggered buffer layout, and both MS5611/MS5607 compensation paths.

