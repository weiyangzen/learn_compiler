# Research: sources/linux/include/asm-generic/bitops/builtin-__fls.h

## Purpose
Provides a compiler-builtin implementation of `__fls`, the most-significant-set-bit primitive.

## Important APIs/Data Structures
Defines inline `__fls(unsigned long word)` as `BITS_PER_LONG - 1 - __builtin_clzl(word)`.

## Control Flow
The function calls the compiler count-leading-zeros builtin and converts the result to a zero-based bit index.

## Dependencies
Requires `BITS_PER_LONG`, `__builtin_clzl`, and kernel inline/const attributes.

## Integration Points
Used by architecture bitops configurations that prefer compiler builtins for most-set-bit scanning.

## Risks
Input must be nonzero because CLZ builtins are undefined for zero. `BITS_PER_LONG` must match the width of `unsigned long`.

## Test/Build Signals
Bitops tests with single high bits and all-ones values validate the index conversion across 32-bit and 64-bit builds.
