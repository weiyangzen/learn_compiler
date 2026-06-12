# Research: sources/linux/include/asm-generic/bitops/__fls.h

## Purpose
Implements the generic `__fls` primitive, returning the zero-based index of the most significant set bit in a nonzero word.

## Important APIs/Data Structures
Defines `generic___fls(unsigned long word)` and maps `__fls(word)` to it unless `__HAVE_ARCH___FLS` is defined.

## Control Flow
The function shifts the word right in decreasing chunk sizes when high chunks are present, adding 32 on 64-bit builds, then 16, 8, 4, 2, and 1 to the result.

## Dependencies
Includes `asm/types.h` and uses `BITS_PER_LONG` to select 32-bit versus 64-bit behavior.

## Integration Points
Used by bitmap sizing, page/order calculations, masks, and generic bitops needing most-significant-bit position.

## Risks
The input must be nonzero. Incorrect 64-bit handling would break high-bit calculations on 64-bit architectures.

## Test/Build Signals
Bitops tests should cover single-bit words, all-ones words, and high bits on both 32-bit and 64-bit configurations.
