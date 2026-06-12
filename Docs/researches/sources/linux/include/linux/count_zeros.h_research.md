# Research: sources/linux/include/linux/count_zeros.h

## Purpose
Provides helpers for counting leading and trailing zero bits in an `unsigned long` value.

## Important APIs/Data Structures
`count_leading_zeros(unsigned long x)` returns the number of zero bits before the most significant set bit, or `BITS_PER_LONG` when `x` is zero. It dispatches to `fls()` when `unsigned long` is 32 bits and `fls64()` otherwise. `count_trailing_zeros(unsigned long x)` returns the number of zero bits after the least significant set bit, or `BITS_PER_LONG` when `x` is zero, using `__ffs()` for nonzero values.

## Control Flow
At runtime, callers pass an `unsigned long` and receive a count in the range `0..BITS_PER_LONG`. Both helpers explicitly define zero-input behavior before or around architecture bit operations.

## Dependencies
The dependency is `asm/bitops.h` and the architecture-provided `BITS_PER_LONG`, `fls()`, `fls64()`, and `__ffs()` primitives.

## Integration Points
Callers needing word-size zero counts can include this header without manually selecting 32-bit versus 64-bit leading-bit primitives. It is useful in bitmap, arithmetic, and encoding code that must be portable across architectures.

## Risks
Width selection depends on `sizeof(unsigned long)` and `BITS_PER_LONG` matching architecture bitops behavior. Architecture bitops inconsistencies can leak through this wrapper.

## Test/Build Signals
Build on 32-bit and 64-bit architectures. Unit-style checks should cover zero, one, high-bit-only, all-ones, and mixed-bit `unsigned long` values.
