# Research: sources/linux/tools/include/linux/align.h

## Purpose
Defines common alignment macros for tools code.

## Important APIs/data structures
`ALIGN`, `ALIGN_DOWN`, and `IS_ALIGNED`.

## Control flow
Macros expand to kernel alignment formulas using the provided alignment value; `IS_ALIGNED` masks low bits to test alignment.

## Dependencies
Includes `uapi/linux/const.h` for `__ALIGN_KERNEL`.

## Integration points
Used by memory, bitmap, and page helpers such as `linux/mm.h` and `linux/bitmap.h`.

## Risks
Alignment values are expected to be powers of two. Macro arguments may be evaluated as part of expressions, so callers should avoid side effects.

## Test/build signals
Compile-time and unit spot checks for aligned, unaligned, upward, and downward cases.
