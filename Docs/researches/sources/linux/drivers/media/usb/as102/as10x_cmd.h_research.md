# Research: sources/linux/drivers/media/usb/as102/as10x_cmd.h

## Purpose
This header defines the AS10x firmware control protocol ABI: command IDs, packed request/response bodies, the common command header, token storage, and function declarations.

## Important APIs/data structures
`enum control_proc` defines command and response procedure IDs. `struct as10x_cmd_header_t` carries request ID, service program ID, service version, and data length. `struct as10x_cmd_t` contains the header plus a union of all command bodies, including tune, TPS, PID filter, streaming, context, register, dump, and raw-data commands.

## Control flow
Command source files allocate no protocol objects; they fill the union fields defined here and send `HEADER_SIZE + sizeof(body.req)` bytes. Response parsing checks the command-specific `proc_id` and error byte fields from these structures.

## Dependencies
The header includes `as102_fe_types.h` for tune, TPS, stats, filter, and register payload structures. It depends on Linux endian integer types.

## Integration points
This is the central contract between AS102 DVB/frontend code, AS10x command builders, and the USB transport token buffers.

## Risks
All structures are packed and must match firmware byte layout. Modifying union members, response field names, or enum values can silently break device communication. Some responses use slightly different error field names, so common parsing only works for compatible layouts.

## Test/build signals
Compile-time signals include clean builds of all `as10x_cmd*.c` files. Runtime protocol tests should exercise turn on/off, tuning, PID filter add/delete, start/stop streaming, context get/set, and demod stats to catch layout regressions.
