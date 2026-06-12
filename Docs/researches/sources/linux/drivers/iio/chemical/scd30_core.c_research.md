# Research: sources/linux/drivers/iio/chemical/scd30_core.c

## Purpose
This is the bus-independent IIO core for the Sensirion SCD30 CO2, temperature, and humidity sensor. It owns device reset/start/stop sequencing, regulator handling, IIO channels, direct reads, triggered buffers, calibration sysfs attributes, and suspend/resume behavior while delegating the wire protocol to a caller-provided `scd30_command_t`.

## Important APIs/Data Structures
The main entry point is exported `scd30_probe(dev, irq, name, priv, command)` in namespace `IIO_SCD30`. `struct scd30_state` comes from `scd30.h` and stores the bus private pointer, command callback, regulator, IRQ, mutex, completion, pressure compensation, sample interval, and cached measurements. Important IIO hooks are `scd30_read_raw()`, `scd30_write_raw()`, `scd30_read_avail()`, and `scd30_trigger_handler()`.

## Control Flow
Probe allocates an IIO device, enables `vdd`, resets the sensor, optionally sets up a hardware trigger from the DRDY IRQ, configures a triggered buffer, reads firmware version, programs the default interval, starts measurement, and registers cleanup actions. Direct reads claim direct mode, wait for a measurement through IRQ or polling, read three IEEE754 values, convert them to fixed-point integers, and return the addressed channel.

## Dependencies
It depends on IIO core/buffer/trigger APIs, regulator APIs, completions, mutexes, IRQ helpers, byteorder helpers, and `scd30.h` command definitions. Bus glue is provided by `scd30_i2c.c` or `scd30_serial.c`.

## Integration Points
The I2C and serdev modules import `IIO_SCD30`, pass their transport command function to `scd30_probe()`, and reuse exported `scd30_pm_ops`. Userspace sees pressure compensation output, CO2 concentration, temperature, humidity, sampling frequency, auto calibration, and forced calibration attributes.

## Risks
Measurement timing is tied to sample interval and may time out on slow hardware. IRQ enable/disable balancing is delicate because IRQs are normally disabled outside a measurement or trigger window. `scd30_float_to_fp()` is a simplified converter and assumes sensor-provided normal finite values. Calibration writes must remain serialized with direct/buffered reads.

## Test/Build Signals
Build coverage requires the SCD30 core plus at least one bus module. Runtime signals include firmware version logs, successful IIO registration, sysfs reads for all channels, trigger-buffer captures, pressure/sampling-frequency writes, and suspend/resume cycling without losing measurement restart.
