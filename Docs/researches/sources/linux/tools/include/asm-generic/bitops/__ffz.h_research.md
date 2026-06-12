# Research: sources/linux/tools/include/asm-generic/bitops/__ffz.h

## Purpose

`__ffz.h` provides `ffz()`, the generic find-first-zero helper.

## Important APIs and Data Structures

- `ffz(x)` is a macro defined as `__ffs(~(x))`.

## Control Flow

The macro inverts the input word and delegates to `__ffs()` to find the lowest zero bit in the original word.

## Dependencies

It depends on `__ffs()` being available before use, typically through the aggregate bitops include order.

## Integration Points

`ffz()` is part of the generic tools bitops API used by Linux-like userspace code.

## Risks

The result is undefined when no zero bit exists, because `__ffs(0)` is undefined. Callers must ensure the input is not all ones for the relevant word size.

## Test and Build Signals

Checks should verify `ffz(0) == 0` and `ffz(1) == 1`. All-ones input should be excluded or guarded in tests.
