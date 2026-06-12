# Research: sources/linux/drivers/media/dvb-frontends/as102_fe.h

## Purpose
This header declares the callback interface and attach function used to expose an Abilis AS102 receiver as a DVB frontend.

## Important APIs/data structures
- `struct as102_fe_ops` defines host-provided operations for tuning, reading TPS, reading status, reading demod stats, and controlling streaming.
- `as102_attach()` creates the DVB frontend from a name, callback table, private host context, and eLNA configuration.
- The header includes `as102_fe_types.h` for AS10x command/status structures.

## Control flow
There is no runtime control flow in the header. The callback table defines the control-flow inversion used by `as102_fe.c`: DVB frontend calls are translated into parent-driver operations.

## Dependencies
The header depends on AS10x type definitions and DVB frontend declarations from the including compilation unit. It uses fixed-width integer types for eLNA configuration and AS10x fields.

## Integration points
AS102 transport drivers include this header, implement `struct as102_fe_ops`, and call `as102_attach()`. The returned `struct dvb_frontend` is then registered with DVB core by the parent.

## Risks
The header has no include guard of its own, relying on the included type header guard only for part of its content. It does not provide a disabled-by-Kconfig stub, so callers must be conditionally compiled or linked with the frontend implementation.

## Test/build signals
Build signal is successful compilation of parent drivers that fill all callback members. Runtime signal is a non-null frontend returned by `as102_attach()` and callback traffic during tune/status operations.
