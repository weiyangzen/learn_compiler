# Research: sources/linux/lib/crc/crc4.c

## Purpose
Implements a compact CRC4 calculation over a caller-specified number of bits in a 64-bit value.

## Important APIs/Data Structures
Defines private nibble table `crc4_tab[]` and exports GPL symbol `crc4(uint8_t c, uint64_t x, int bits)`.

## Control Flow
`crc4()` masks off bits above the requested width, rounds the width up to a nibble boundary, then walks from the most significant nibble down, updating the 4-bit CRC through the lookup table.

## Dependencies
Depends on `<linux/crc4.h>`, module/export infrastructure, and the polynomial 0b10111 encoded in the table.

## Integration Points
Selected by `CONFIG_CRC4` for small protocol fields that store short CRCs in integer values rather than byte buffers.

## Risks
The expression `(1ull << bits)` is only safe for bit counts below 64; callers must keep `bits` in the expected range. The input is treated as left-aligned after masking, so callers must use the same bit ordering as the implementation.

## Test/Build Signals
Signals include `crc4.o` build under `CONFIG_CRC4`, GPL export resolution, and known-vector checks for bit widths that are not multiples of four.
