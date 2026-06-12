# Research: sources/linux/drivers/iio/chemical/scd30.h

## Purpose
This header defines the shared interface and state for Sensirion SCD30 CO2 sensor core and transport drivers. It declares command IDs, the transport command callback type, common state fields, PM ops, and the shared probe entry point.

## Important APIs/data structures
`enum scd30_cmd` lists high-level sensor operations such as start/stop measurement, measurement interval, readiness check, measurement read, self-calibration, forced recalibration, temperature offset, firmware version, and reset. `scd30_command_t` abstracts transport-specific command execution. `struct scd30_state` stores lock, device, regulator, completion, transport private pointer, IRQ, pressure compensation, interval, latest measurements, and command callback. `scd30_probe()` and `scd30_pm_ops` are exported to transports.

## Control flow
There is no executable flow in this header. Transport drivers implement `scd30_command_t`, then call `scd30_probe()` with device, IRQ, name, private data, and command callback. The core uses this state to serialize commands, manage measurement readiness, and share PM behavior.

## Dependencies
The header depends on Linux completion, device, mutex, PM, regulator, and fixed-width type declarations.

## Integration points
It connects SCD30 core logic with I2C and serial transport implementations selected by chemical Kconfig/Makefile entries.

## Risks
The `priv` pointer exists because serdev driver data is already used for IIO; transport implementations must preserve that ownership convention. Pressure compensation is cached because the sensor cannot report the current value back. The command enum omits altitude compensation by design.

## Test/build signals
Build signals include successful compilation of SCD30 core and transport drivers against this header. Runtime signals include transport callbacks receiving the expected command IDs, completion use for measurement readiness, regulator handling, and PM callbacks using shared state consistently.
