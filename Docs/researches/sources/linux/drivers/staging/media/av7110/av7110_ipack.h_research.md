# Research: sources/linux/drivers/staging/media/av7110/av7110_ipack.h

## Purpose
`av7110_ipack.h` is the public header for the AV7110 PES repacker implemented in `av7110_ipack.c`. It exposes lifecycle, reset, flush, and streaming input functions for `struct ipack`.

## Important APIs/data structures
- `av7110_ipack_init(struct ipack *p, int size, void (*func)(u8 *buf, int size, void *priv))` allocates and initializes a repacker.
- `av7110_ipack_reset()` clears parser state without freeing the backing buffer.
- `av7110_ipack_instant_repack()` feeds input bytes into the parser.
- `av7110_ipack_flush()` forces pending indefinite-length PES data out when possible.
- `av7110_ipack_free()` releases the backing buffer.
- `struct ipack` itself comes from `dvb_filter.h`.

## Control flow
Callers are expected to initialize once, feed arbitrary fragments through `av7110_ipack_instant_repack()`, optionally flush at stream boundaries, and free on teardown. Reset can be used between independent streams while reusing allocation.

## Dependencies
The header depends on `struct ipack` and `u8` being visible to the including file, normally through `dvb_filter.h` and kernel type headers. It has no implementation dependencies beyond the matching C file.

## Integration points
This header is included by AV7110 stream repacking users and by `av7110_ipack.c`. The callback signature is the bridge from the parser to downstream PES consumers.

## Risks
The header does not include `dvb_filter.h` itself, so include ordering matters. Callers must not use an uninitialized `struct ipack`, must keep the callback valid for the repacker lifetime, and must avoid using the object after `av7110_ipack_free()`.

## Test/build signals
Compile failures around incomplete `struct ipack` or unknown `u8` expose include-order problems. Runtime validation comes from callback delivery of expected PES buffers after repeated fragmented calls.
