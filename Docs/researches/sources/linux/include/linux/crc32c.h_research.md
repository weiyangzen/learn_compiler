# Research: sources/linux/include/linux/crc32c.h

## Purpose
This header is a compatibility include for CRC-32C users. In this snapshot it only defines an include guard and pulls in `linux/crc32.h`.

## Important APIs/data structures
No new symbols are declared. Callers receive `crc32c()` and related declarations from `linux/crc32.h`.

## Control flow
There is no runtime control flow; preprocessing forwards users to the common CRC-32 header.

## Dependencies
It depends directly on `linux/crc32.h`.

## Integration points
The integration point is source compatibility for code that semantically wants CRC-32C and includes this narrower header.

## Risks
Any CRC-32C API or implementation change must happen in `crc32.h` or backing CRC code. Users may mistakenly expect this header to be independent.

## Test/build signals
Successful compilation of CRC-32C users including only this header is the main signal, with runtime vectors covered by `crc32c()` tests.
