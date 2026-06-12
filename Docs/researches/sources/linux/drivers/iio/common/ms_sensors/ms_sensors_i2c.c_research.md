# Research: sources/linux/drivers/iio/common/ms_sensors/ms_sensors_i2c.c

## Purpose
This file provides common I2C routines for Measurement Specialties humidity/temperature and temperature/pressure sensors. It covers reset, PROM reads, ADC conversion, serial number reads, CRC validation, resolution/heater sysfs helpers, humidity/temperature calculations, PROM CRC, and compensated pressure calculation.

## Important APIs/Data Structures
Exports in namespace `IIO_MEAS_SPEC_SENSORS` include `ms_sensors_reset()`, `ms_sensors_read_prom_word()`, `ms_sensors_convert_and_read()`, `ms_sensors_read_serial()`, `ms_sensors_write_resolution()`, `ms_sensors_show_battery_low()`, `ms_sensors_show_heater()`, `ms_sensors_write_heater()`, `ms_sensors_ht_read_temperature()`, `ms_sensors_ht_read_humidity()`, `ms_sensors_tp_read_prom()`, and `ms_sensors_read_temp_and_pressure()`.

## Control Flow
Consumers initialize device-specific state and call these helpers under or through the embedded mutex. Conversion helpers issue conversion commands, sleep for resolution-specific delays, read ADC bytes, validate CRC where needed, and compute IIO-ready integer values. Pressure reads perform temperature and pressure conversions, then apply first- and second-order compensation using PROM coefficients.

## Dependencies
It depends on I2C SMBus/master APIs, mutexes, delays, sysfs emit helpers, endian helpers, and the local `ms_sensors_i2c.h` structures.

## Integration Points
Concrete MS/HTU/TSYS/MS8607-style IIO drivers include the header and import the helper namespace. The helpers do not register IIO devices themselves; they implement shared low-level and conversion behavior.

## Risks
CRC routines modify PROM scratch values temporarily and must restore them. Conversion timing arrays must match sensor resolution indexes. The pressure compensation path uses signed 64-bit arithmetic and is sensitive to coefficient layout. `ms_sensors_show_serial()` is declared in the header but not implemented in this file.

## Test/Build Signals
Build consumers and check namespace imports. Runtime validation includes reset timing, serial-number CRC, heater/battery/config register access, humidity/temperature CRC rejection, PROM CRC rejection, and pressure/temperature values across low-temperature compensation cases.
