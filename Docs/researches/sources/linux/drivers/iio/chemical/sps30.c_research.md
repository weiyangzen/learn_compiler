# Research: sources/linux/drivers/iio/chemical/sps30.c

## Purpose
This is the bus-independent IIO core for the Sensirion SPS30 particulate matter sensor. It exposes PM1, PM2.5, PM4, and PM10 mass concentration channels, triggered buffering, fan-cleaning controls, auto-cleaning period controls, and shared probe logic for I2C and serial transports.

## Important APIs/Data Structures
The exported `sps30_probe(dev, name, priv, ops)` is in namespace `IIO_SPS30`. `struct sps30_state` and `struct sps30_ops` are declared in `sps30.h`. Key routines include `sps30_do_meas()`, `sps30_do_reset()`, `sps30_read_raw()`, and `sps30_trigger_handler()`. `sps30_channels[]` defines four mass-concentration scan channels plus timestamp.

## Control Flow
Probe allocates the IIO device, stores bus ops/private data, resets the sensor, reads device info through the transport, registers a cleanup action to stop measurement, sets up a triggered buffer, and registers the IIO device. Measurements lazily start the sensor after reset, read big-endian IEEE754 values through transport ops, convert them into centi-units, and clamp to 3000 ug/m3.

## Dependencies
It depends on IIO core/buffer/trigger helpers, mutexes, endian helpers, and transport-specific implementations of `struct sps30_ops`.

## Integration Points
`sps30_i2c.c` and `sps30_serial.c` call this core and import `IIO_SPS30`. Userspace sees processed mass concentration and scale attributes plus `start_cleaning`, `cleaning_period`, and `cleaning_period_available`.

## Risks
Transport ops must return full measurement payloads in the expected IEEE754 format. Cleaning period writes require a reset to make subsequent reads current; reset failure leaves changed hardware state but stale reads. The direct read path reads only the number of values needed for the requested channel.

## Test/Build Signals
Build requires the core and a transport module. Runtime checks include reset/info logs, each PM channel read, triggered-buffer scans with four values, fan-cleaning sysfs write, cleaning-period read/write/reset behavior, and cleanup stopping active measurement.
