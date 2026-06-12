# Research: sources/linux/include/asm-generic/bitops/ffz.h

## Purpose
Defines the generic find-first-zero bit helper.

## Important APIs/Data Structures
Defines `ffz(x)` as `__ffs(~(x))`, returning the zero-based index of the least significant zero bit in a word.

## Control Flow
The macro inverts the input and delegates to `__ffs`; no standalone function is present.

## Dependencies
Requires `__ffs` to be available from the bitops include path.

## Integration Points
Used by bitmap and allocator code that scans for an available zero bit.

## Risks
If all bits in `x` are set, `~x` is zero and `__ffs` zero-input rules apply; callers must ensure a zero bit exists or use bounded bitmap helpers.

## Test/Build Signals
Bitmap tests should cover words with low zero bits, high zero bits, and guarded all-ones cases through higher-level APIs.
