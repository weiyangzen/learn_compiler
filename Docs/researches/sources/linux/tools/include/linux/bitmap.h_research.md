# Research: sources/linux/tools/include/linux/bitmap.h

## Purpose
Implements userspace tools bitmap allocation, initialization, logical operations, comparisons, setting, clearing, and search integration.

## Important APIs/data structures
`DECLARE_BITMAP`, `bitmap_zero`, `bitmap_fill`, `bitmap_copy`, `bitmap_empty`, `bitmap_full`, `bitmap_weight`, `bitmap_or`, `bitmap_and`, `bitmap_andnot`, `bitmap_xor`, `bitmap_equal`, `bitmap_intersects`, `bitmap_subset`, `bitmap_set`, `bitmap_clear`, `bitmap_alloc`, `bitmap_zalloc`, and `bitmap_free`.

## Control flow
Small constant bitmaps use direct single-word operations and masks; larger or dynamic sizes call external `__bitmap_*` helpers. Allocation sizes round bit counts to bytes, zero/fill uses `memset`, and set/clear loops handle first and last partial words via masks.

## Dependencies
Includes string, stdlib, `asm-generic/bitsperlong.h`, `linux/align.h`, `linux/bitops.h`, `linux/find.h`, and `linux/kernel.h`.

## Integration points
Central bitmap API for tools code, with find-bit helpers supplied through `linux/find.h` and primitive bit operations from `linux/bitops.h`.

## Risks
Several operations delegate to external implementations that must be linked. Correct masking of tail bits is critical when `nbits` is not word-aligned.

## Test/build signals
Bitmap unit tests should cover empty/full/weight, partial final words, allocation sizing, and operations that cross word boundaries.
