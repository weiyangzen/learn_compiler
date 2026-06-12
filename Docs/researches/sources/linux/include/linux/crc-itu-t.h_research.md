# Research: sources/linux/include/linux/crc-itu-t.h

## Purpose
This header declares ITU-T 16-bit CRC helpers and lookup table access.

## Important APIs/data structures
It exports `crc_itu_t_table[256]`, `crc_itu_t(u16 crc, const u8 *buffer, size_t len)`, and inline `crc_itu_t_byte()`.

## Control flow
The buffer function accumulates a 16-bit CRC over multiple bytes. The inline byte function shifts the current CRC right and indexes the table by `(crc ^ data) & 0xff`.

## Dependencies
It relies on kernel integer typedefs and `size_t` being available to includers.

## Integration points
The helper is used by protocol and driver code that specifically needs the ITU-T CRC variant rather than CCITT or T10-DIF variants.

## Risks
Using this helper for the wrong CRC-16 variant will produce valid-looking but incompatible checksums. Seed and endian expectations must match the caller's protocol.

## Test/build signals
Known-answer CRC vectors and chunked-update equivalence are the primary test signals. Build coverage comes from modules that include the header and link the backing table/function.
