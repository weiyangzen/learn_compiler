# Research: sources/linux/include/linux/crc-ccitt.h

## Purpose
This header declares CRC-CCITT checksum helpers and the 256-entry lookup table used by byte-wise updates.

## Important APIs/data structures
It exports `crc_ccitt_table[256]`, `crc_ccitt(u16 crc, const u8 *buffer, size_t len)`, and inline `crc_ccitt_byte()`, which updates the CRC by shifting and table lookup.

## Control flow
Callers seed a 16-bit CRC and pass a buffer to compute an accumulated value. The byte helper performs one update step using the high byte of the current CRC XORed with input data as the table index.

## Dependencies
It relies on fixed-width integer types and `size_t` from common kernel includes in users.

## Integration points
It integrates protocol, storage, and device drivers that use CCITT-style 16-bit CRCs.

## Risks
CRC variants differ by polynomial, initial seed, byte order, and final XOR; callers must use the matching helper for their protocol. The lookup table must stay synchronized with the algorithm.

## Test/build signals
Build coverage comes from drivers including this header. Runtime tests should use known CRC-CCITT vectors and incremental byte-vs-buffer equivalence.
