# Research: sources/linux/drivers/iio/chemical/atlas-ezo-sensor.c

## Purpose
This I2C IIO driver supports Atlas Scientific EZO CO2, O2, and humidity sensors. It issues text command reads and exposes one direct channel per device type.

## Important APIs/data structures
`struct atlas_ezo_device` describes the channel table, channel count, and measurement delay for each supported EZO type. `struct atlas_ezo_data` stores the I2C client, selected chip descriptor, mutex, and response buffer. `ATLAS_CONCENTRATION_CHANNEL()` defines CO2 and O2 concentration channels.

## Control flow
Probe uses match data to choose the device descriptor, sets direct-mode IIO metadata, initializes state, and registers the device. Raw reads send ASCII command `R`, sleep for the device integration delay, receive the response, require status byte `1`, remove a decimal point from the ASCII value, parse it as an integer, and return it. Scale differs for CO2, O2, and humidity.

## Dependencies
The driver depends on I2C SMBus byte writes, I2C master receive, mutex serialization, delay helpers, string parsing, firmware match data, and IIO direct callbacks.

## Integration points
It binds to I2C IDs `atlas-co2-ezo`, `atlas-o2-ezo`, and `atlas-hum-ezo`, and matching OF compatibles. Userspace consumes one channel whose meaning is selected by compatible.

## Risks
`atlas_ezo_read_raw()` rejects non-concentration channels before scale handling, so the humidity channel's advertised raw/scale callbacks appear unreachable. The decimal sanitization assumes a simple positive ASCII numeric response. Busy or non-ready responses collapse to `-EBUSY`.

## Test/build signals
Build with I2C and IIO. Runtime checks include CO2/O2 command-response parsing, status-byte rejection, integration delay behavior, scale values per modifier, and validation of the humidity path given the type check.
