# Research: sources/linux/tools/include/linux/bitops.h

## Purpose
Exposes kernel-style bit operation helpers, bit-count conversions, hweight, find-last-set, rotate, and sign-extension helpers for tools.

## Important APIs/data structures
`BITS_TO_LONGS/U64/U32/BYTES`, `BYTES_TO_BITS`, hweight declarations, `__set_bit`-style wrappers, `test_bit`, `for_each_set_bit`, `for_each_clear_bit`, `hweight_long`, `fls_long`, `rol32`, and `sign_extend64`.

## Control flow
The `bitop` macro casts addresses through volatile unsigned long pointers and dispatches to generic primitive helpers. Iteration macros repeatedly call find-bit functions. `sign_extend64` shifts left then arithmetic-shifts right by a computed amount.

## Dependencies
Includes `asm/types.h`, `linux/bits.h`, `linux/compiler.h`, and `asm-generic/bitops.h` after defining word-size fallbacks.

## Integration points
This is the public tools entry point for bit operations used by bitmap, hash, jhash, log2, and many compatibility headers.

## Risks
The wrapper bit operations are non-atomic where backed by generic non-atomic helpers. Include order must provide `DIV_ROUND_UP` or compatible math macros through the surrounding kernel header set.

## Test/build signals
Compile and run bitops smoke tests for set/clear/test, hweight, rotate, sign-extension, and find-bit iteration.
