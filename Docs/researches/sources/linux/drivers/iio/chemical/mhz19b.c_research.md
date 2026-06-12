# Research: sources/linux/drivers/iio/chemical/mhz19b.c

## Purpose
This serdev IIO driver supports the Winsen MH-Z19B CO2 sensor over UART. It exposes a raw CO2 concentration channel and write-only calibration controls for automatic baseline correction and forced zero/span calibration.

## Important APIs/data structures
`struct mhz19b_state` stores the serdev device, completion, receive index, and aligned nine-byte command/response buffer. `mhz19b_serdev_cmd()` formats command frames, writes them synchronously, waits for response for read commands, validates checksum, and returns decoded CO2 ppm.

## Control flow
Probe configures serdev at 9600 8N1 without flow control, allocates the IIO device, enables `vin`, initializes completion state, and registers one CO2 concentration channel. Raw reads send command `0x86`, wait up to 100 ms for a nine-byte response, validate checksum, and return the big-endian CO2 value. Calibration sysfs writes send ABC enable/disable, zero-point, or span-point commands without expecting a response. The receive callback appends incoming bytes and completes when exactly one command-sized frame is collected.

## Dependencies
The driver depends on SERIAL_DEV_BUS, serdev callbacks, completions, regulator enable, unaligned big-endian helpers, IIO sysfs attributes, and string-to-bool/u16 parsing.

## Integration points
It binds to OF compatible `winsen,mhz19b`. Userspace sees `in_concentration_co2_raw`, `calibration_auto_enable`, and `calibration_forced_value`.

## Risks
The receive callback assumes chunks fit the remaining buffer and only completes on exactly nine bytes; oversized or misaligned serial data can corrupt framing. There is no mutex around command/response state, so concurrent sysfs reads/writes could interleave commands. Calibration commands have strict environmental requirements documented only in comments.

## Test/build signals
Build with SERIAL_DEV_BUS, regulator, and IIO. Runtime checks include UART setup, regulator enable, successful read command/response and checksum validation, timeout behavior, ABC toggle command bytes, span range enforcement, zero calibration command, and handling of partial serial receives.
