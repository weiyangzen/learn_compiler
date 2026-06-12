# Research: sources/linux/include/linux/crc32poly.h

## Purpose
This header centralizes CRC-32 polynomial constants for little-endian CRC-32, big-endian CRC-32, and little-endian CRC-32C.

## Important APIs/data structures
It defines `CRC32_POLY_LE`, `CRC32_POLY_BE`, and `CRC32C_POLY_LE`. There are no functions or data structures.

## Control flow
There is no runtime control flow. The constants are consumed at compile time by CRC table generators or implementations.

## Dependencies
The header has no external dependencies beyond the C preprocessor.

## Integration points
It integrates CRC implementations, table construction, and architecture acceleration code that need shared polynomial values.

## Risks
These constants are mathematical ABI for checksum algorithms. Any change would alter all computed CRC values. Callers must choose the endian/reflected form that matches their update algorithm.

## Test/build signals
CRC known-answer tests indirectly validate these constants. Build coverage comes from CRC implementations including the header.
