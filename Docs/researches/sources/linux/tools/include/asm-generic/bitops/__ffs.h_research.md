# Research: sources/linux/tools/include/asm-generic/bitops/__ffs.h

## Purpose

`__ffs.h` provides the generic implementation of `__ffs()`, which returns the index of the least significant set bit in a word.

## Important APIs and Data Structures

- `__ffs(unsigned long word)` returns a zero-based bit index.
- It uses `__BITS_PER_LONG` to include the 64-bit high/low split when needed.

## Control Flow

The function accumulates an offset by testing whether progressively smaller low portions of the word are zero. It shifts right past zero ranges and returns the final bit index.

## Dependencies

It depends on tools asm type and bits-per-long headers and on `__always_inline` being defined by the compiler/header environment.

## Integration Points

The helper is included by the generic bitops aggregate and is also used by `ffz()` through inversion.

## Risks

The result is undefined when `word` is zero; callers must check first. The implementation assumes standard unsigned long width matching `__BITS_PER_LONG`.

## Test and Build Signals

Unit-style checks should verify `__ffs(1) == 0`, `__ffs(8) == 3`, and 64-bit positions when built on 64-bit tools targets. Zero input should not be treated as a valid tested case.
