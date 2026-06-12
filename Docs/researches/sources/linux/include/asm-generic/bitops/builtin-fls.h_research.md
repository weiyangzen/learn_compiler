# Research: sources/linux/include/asm-generic/bitops/builtin-fls.h

## Purpose
Provides a compiler-builtin implementation of `fls`, returning the one-based index of the most significant set bit in an unsigned int.

## Important APIs/Data Structures
Defines inline `fls(unsigned int x)` using `sizeof(x) * 8 - __builtin_clz(x)`, with an explicit zero-input check returning 0.

## Control Flow
The helper branches on `x == 0`; nonzero values use the compiler count-leading-zeros builtin and convert to one-based position.

## Dependencies
Requires `__builtin_clz` and kernel inline/const attributes.

## Integration Points
Used by bitops consumers needing zero-safe most-set-bit position for `int` values.

## Risks
The zero guard is essential because CLZ on zero is undefined. Width assumptions are tied to `unsigned int`.

## Test/Build Signals
Bitops tests should cover zero, powers of two, all-ones, and top-bit values under optimized builds.
