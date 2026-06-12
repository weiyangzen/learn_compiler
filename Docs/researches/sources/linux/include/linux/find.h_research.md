# Research: sources/linux/include/linux/find.h

## Purpose
This header provides bitmap bit-search primitives and iteration macros used throughout the kernel.

## Important APIs/Data Structures
Primitive APIs include `_find_next_bit`, `_find_next_and_bit`, `_find_next_andnot_bit`, `_find_next_or_bit`, `_find_next_zero_bit`, `_find_first_bit`, `_find_first_zero_bit`, `_find_last_bit`, nth-bit helpers, little-endian variants, and `find_random_bit`. Inline wrappers include `find_next_bit`, `find_first_bit`, `find_next_zero_bit`, and logical and/or/andnot variants. Iteration macros include `for_each_set_bit`, `for_each_clear_bit`, range variants, wrap variants, and clump8 iteration.

## Control Flow
Small compile-time bitmap sizes use inline word masking and `__ffs`/`ffz`; larger or non-constant sizes dispatch to out-of-line helpers. Iterator macros repeatedly call the find helpers until the returned bit reaches the size limit.

## Dependencies
It must be included through `linux/bitmap.h` and depends on `linux/bitops.h`.

## Integration Points
CPU masks, nodemasks, resource allocators, scheduler masks, fd bitmaps, and driver bitmaps use these helpers for efficient scans.

## Risks
Off-by-one masks around `size`, `offset`, and wrap iteration can cause missed bits or out-of-range reads. The include guard enforces inclusion through bitmap infrastructure.

## Test/Build Signals
Build signals are broad bitmap users. Runtime signals include bitmap selftests for first/next/nth bits, endian-specific scans, wrap iteration, and small-constant optimization behavior.
