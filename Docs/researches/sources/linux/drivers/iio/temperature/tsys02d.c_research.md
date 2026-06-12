# Research: sources/linux/drivers/iio/temperature/tsys02d.c

## Purpose
This driver exposes the Measurement Specialties TSYS02D temperature sensor through IIO. It delegates reset, serial-number, temperature, resolution, and battery-low operations to the shared `ms_sensors_i2c` helper layer.

## Important APIs/Data Structures
- The private state is `struct ms_ht_dev` from the common helper header.
- `tsys02d_samp_freq[]` and `tsys02d_show_samp_freq` map four resolution indices to exposed sampling frequencies.
- `tsys02d_read_raw()` reports processed temperature and current sampling frequency.
- `tsys02d_write_raw()` maps requested sampling frequency to resolution index and writes it through `ms_sensors_write_resolution()`.
- `battery_low` is exposed via `IIO_DEVICE_ATTR`.

## Control Flow
Probe checks I2C capabilities, allocates the IIO device with `ms_ht_dev` private data, initializes resolution index and lock, resets the sensor, reads/logs its serial number, and registers IIO. Processed temperature reads call `ms_sensors_ht_read_temperature()`. Sampling-frequency writes search the supported frequency table, lock the helper state, update resolution, and write the device resolution.

## Dependencies
The file depends on IIO core/sysfs, I2C, and `../common/ms_sensors/ms_sensors_i2c.h`, importing `IIO_MEAS_SPEC_SENSORS`. It binds to I2C ID `tsys02d`.

## Integration Points
IIO users get a processed temperature channel, shared sampling-frequency attribute, `sampling_frequency_available`, and `battery_low`. The Measurement Specialties helper layer owns the actual protocol details for conversion, reset, serial, resolution, and battery status.

## Risks
No OF match table is provided in this file, so non-I2C-ID instantiation depends on external modalias behavior. Sampling frequency is represented as integer hertz only. There is no explicit PM or regulator handling. Shared helper behavior is a hidden dependency for timing and error semantics.

## Test/Build Signals
Build should confirm the common helper namespace is available. Runtime tests should cover reset, serial logging, processed temperature read, all four sampling-frequency writes, battery-low attribute read, and unsupported frequency rejection.
