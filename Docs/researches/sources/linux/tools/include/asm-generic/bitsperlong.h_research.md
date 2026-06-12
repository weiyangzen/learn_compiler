# Research: sources/linux/tools/include/asm-generic/bitsperlong.h

## Purpose
Defines the tools view of machine word width and a helper for compile-time small bitmap sizes.

## Important APIs/data structures
`BITS_PER_LONG`, `BITS_PER_LONG_LONG`, and `small_const_nbits(nbits)`.

## Control flow
Uses compiler-provided `__SIZEOF_LONG__` when present, otherwise `__WORDSIZE`, then verifies it matches the UAPI `__BITS_PER_LONG` value.

## Dependencies
Includes `uapi/asm-generic/bitsperlong.h` and expects compiler macros such as `__CHAR_BIT__`.

## Integration points
Used by bitops, bitmap, find-bit, and hash helpers to choose word-sized algorithms and constant fast paths.

## Risks
A mismatch with the selected UAPI architecture header triggers a hard compile error. `small_const_nbits` only optimizes positive constant sizes no larger than one word.

## Test/build signals
Cross-builds for 32- and 64-bit targets are the best signal; compile checks should exercise `small_const_nbits` in bitmap/find helpers.
