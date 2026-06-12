# Research: sources/linux/include/linux/crc4.h

## Purpose
This header declares a CRC-4 helper for compact checksum use cases.

## Important APIs/data structures
The public API is `crc4(uint8_t c, uint64_t x, int bits)`, which updates a 4-bit CRC seed over a specified number of bits from a 64-bit value.

## Control flow
Callers provide an initial CRC nibble, the input value, and the bit count. The implementation returns the updated 4-bit checksum.

## Dependencies
It relies on fixed-width C integer types being available.

## Integration points
This helper is used by low-level hardware/protocol code that encodes small CRC fields in registers or compact messages.

## Risks
Bit count and bit ordering are critical; a caller using the wrong width can compute a checksum over unintended data. The function name does not identify a polynomial, so users must verify compatibility with their protocol.

## Test/build signals
Known bit-level vectors and boundary tests for small and full-width inputs provide useful signals. Build coverage depends on hardware code selecting this helper.
