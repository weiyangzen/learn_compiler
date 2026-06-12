# Research: sources/linux/include/asm-generic/bitops/__ffs.h

## Purpose
Implements the generic `__ffs` primitive, returning the zero-based index of the least significant set bit in a nonzero word.

## Important APIs/Data Structures
Defines `generic___ffs(unsigned long word)` and maps `__ffs(word)` to it unless `__HAVE_ARCH___FFS` is defined.

## Control Flow
The function conditionally shifts by 32 on 64-bit words, then by 16, 8, 4, 2, and 1, accumulating the bit index as lower chunks are found to be zero.

## Dependencies
Includes `asm/types.h` and depends on `BITS_PER_LONG`.

## Integration Points
Used by bitmap, scheduler, filesystem, and generic bit operations that need fast least-set-bit scans.

## Risks
The input is expected to be nonzero; callers needing zero-safe behavior should use `ffs` or higher-level helpers. Architecture overrides must preserve the same indexing semantics.

## Test/Build Signals
Bitops selftests and bitmap tests validate results across 32-bit and 64-bit builds, including edge bits near word boundaries.
