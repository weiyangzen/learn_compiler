# Research: sources/linux/include/linux/crc7.h

## Purpose
This header declares a big-endian CRC-7 helper.

## Important APIs/data structures
The only public API is `crc7_be(u8 crc, const u8 *buffer, size_t len)`.

## Control flow
Callers seed a 7-bit CRC value and update it over a byte buffer using the big-endian CRC-7 variant.

## Dependencies
It relies on kernel integer typedefs and `size_t`.

## Integration points
CRC-7 is commonly used in compact device protocols such as MMC/SD command paths, so this helper integrates with low-level bus and storage drivers.

## Risks
The result width is narrower than the storage type; callers must mask or place the value according to protocol framing. Wrong endian variant or seed breaks command validation.

## Test/build signals
Known CRC-7 vectors and protocol command checksum tests are the best validation signals.
