# Research: sources/linux/lib/bcd.c

## Purpose
`bcd.c` provides small exported helpers to convert between packed binary-coded decimal and binary integers.

## Important APIs and Data Structures
- `_bcd2bin(unsigned char val)` converts a packed BCD byte to an unsigned integer.
- `_bin2bcd(unsigned val)` converts an unsigned integer to a packed BCD byte.
- Both helpers are exported for other kernel code.

## Control Flow
`_bcd2bin()` extracts the low digit and adds ten times the high nibble. `_bin2bcd()` uses an integer multiply/shift approximation to compute `val / 10`, then places the tens digit in the high nibble and the remainder in the low nibble.

## Dependencies
The file depends on `linux/bcd.h` for declarations and `linux/export.h` for exported symbols.

## Integration Points
Used by RTC, firmware, and hardware-facing code that exchanges packed BCD values with devices.

## Risks
- The helpers do not validate that BCD nibbles are decimal digits.
- `_bin2bcd()` is intended for values that fit in two decimal digits; larger inputs produce a byte result but not a general decimal encoding.

## Test/Build Signals
- Unit tests should cover 0-99 round trips and invalid BCD inputs such as `0xfa` if callers care about validation.
- Build errors usually indicate declaration mismatch with `linux/bcd.h`.
