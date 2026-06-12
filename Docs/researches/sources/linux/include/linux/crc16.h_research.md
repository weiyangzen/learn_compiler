# Research: sources/linux/include/linux/crc16.h

## Purpose
This header declares a generic CRC-16 calculation function.

## Important APIs/data structures
The only public API is `crc16(u16 crc, const u8 *p, size_t len)`, which updates a caller-provided 16-bit CRC seed over a byte buffer.

## Control flow
Callers pass the current CRC value plus a buffer and receive the accumulated CRC. The header does not expose the polynomial or table details.

## Dependencies
It relies on kernel integer typedefs and `size_t` from includers.

## Integration points
It is a shared checksum helper for drivers and protocols that use the kernel's generic CRC-16 implementation.

## Risks
CRC-16 naming is ambiguous; callers must verify that this implementation matches the protocol polynomial, reflection, and seed requirements.

## Test/build signals
Known-answer CRC-16 vectors and incremental update tests are appropriate. Link-time coverage requires the implementation object to be selected with users.
