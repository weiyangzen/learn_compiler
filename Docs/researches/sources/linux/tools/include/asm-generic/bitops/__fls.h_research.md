# Research: sources/linux/tools/include/asm-generic/bitops/__fls.h

## Purpose

`__fls.h` provides the generic implementation of finding the most significant set bit in an unsigned long.

## Important APIs and Data Structures

- `generic___fls(unsigned long word)` returns the zero-based index of the highest set bit.
- `__fls(word)` maps to `generic___fls(word)` unless `__HAVE_ARCH___FLS` is defined.

## Control Flow

The function starts at `BITS_PER_LONG - 1`, tests whether upper ranges are empty, shifts left past empty ranges, subtracts their widths from the candidate index, and returns the final most-significant bit position.

## Dependencies

It depends on tools asm types and `BITS_PER_LONG`, plus compiler attributes such as `__always_inline` and `__attribute_const__` from the include environment.

## Integration Points

It is included by the generic bitops aggregate and supports higher-level bit scanning helpers in tools code.

## Risks

The result is undefined for zero input. Architecture-specific overrides can replace the macro, so behavior and performance may differ by target.

## Test and Build Signals

Tests should verify powers of two and mixed values, such as `__fls(1) == 0` and the top bit for `unsigned long`. Zero should be guarded before calling.
