# Research: sources/linux/include/asm-generic/bitops/ext2-atomic-setbit.h

## Purpose
Provides ext2 atomic bit-operation mappings for architectures where little-endian test-and-set/clear bitops are suitable directly.

## Important APIs/Data Structures
Defines `ext2_set_bit_atomic(l, nr, addr)` as `test_and_set_bit_le(nr, addr)` and `ext2_clear_bit_atomic(l, nr, addr)` as `test_and_clear_bit_le(nr, addr)`. The lock parameter is unused.

## Control Flow
The macros directly invoke little-endian atomic bitops and return their previous-bit result.

## Dependencies
Requires little-endian bitops helpers to be available from the surrounding bitops include path.

## Integration Points
Used by ext2-style filesystem bitmap code on architectures that can use endian-aware atomic bitops without an external lock.

## Risks
The lock argument being ignored is only valid when the underlying little-endian bitops are truly atomic for the target. Wrong selection can corrupt filesystem bitmaps.

## Test/Build Signals
Filesystem bitmap tests and ext2/ext-family mount/write stress validate correct atomic allocation and freeing behavior.
