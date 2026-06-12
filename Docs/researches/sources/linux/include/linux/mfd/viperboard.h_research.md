# Research: sources/linux/include/linux/mfd/viperboard.h

## Purpose
This header defines USB protocol constants and packed message formats for the Nano River Technologies Viperboard MFD bridge, mainly exposing USB-backed I2C, ADC, and GPIO control.

## Important APIs/data structures
Constants define USB endpoints, control request types, timeouts, request IDs, I2C frequencies, and I2C command values. Packed structs describe write, read, status, data, and address messages with fixed USB-level maximum size `VPRBRD_I2C_MSG_LEN`. `struct vprbrd` stores the USB device, serialization mutex, shared transfer buffer, and platform device.

## Control flow
Drivers build packed messages in `vprbrd.buf`, serialize transfers with `lock`, and send vendor USB requests to endpoints or control requests. I2C operations use command-specific headers for address, write, read, and status phases.

## Dependencies
It includes kernel types and USB headers and references mutex and platform device types through included kernel facilities.

## Integration points
MFD core, I2C adapter, ADC, and GPIO child drivers share the same `struct vprbrd` and USB protocol constants.

## Risks
The protocol structs are packed and contain multi-byte fields sent over USB; endian assumptions and alignment must be reviewed carefully. The shared buffer requires strict locking to avoid overlapping child-device transfers.

## Test/build signals
Build signals include packed-struct users compiling without size mismatches. Runtime signals include successful firmware version requests, I2C transfers at selected frequencies, ADC reads, GPIO control, and USB timeout/error handling.
