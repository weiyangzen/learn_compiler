# Research: sources/linux/lib/memweight.c

## Purpose
This file counts the total number of set bits in an arbitrary memory range. It is a byte-addressed helper for population-count operations over raw memory.

## Important APIs/Data Structures
The exported API is `memweight(const void *ptr, size_t bytes)`. It uses `hweight8` for unaligned leading/trailing bytes and `bitmap_weight` for aligned long-sized chunks.

## Control Flow
The function first consumes bytes until the pointer is aligned to `sizeof(long)`. It then counts full long words using `bitmap_weight`, adjusts the pointer and byte count, and finally counts remaining bytes individually. The separate tail loop preserves big-endian correctness for partial words.

## Dependencies
It depends on `linux/export.h`, `linux/bug.h`, and `linux/bitmap.h`. A `BUG_ON` guards against an excessive bit count passed into `bitmap_weight`.

## Integration Points
The symbol is exported for kernel users needing bit counts over memory buffers rather than typed bitmaps. It complements bitmap helpers.

## Risks
The input pointer must reference at least `bytes` readable bytes. Extremely large input sizes can trigger the guard. The cast to `unsigned long *` is safe only after the alignment loop.

## Test/Build Signals
There is no listed direct test. Useful validation includes aligned and unaligned buffers, big-endian partial tails, zero bytes, and large ranges below the guard threshold.
