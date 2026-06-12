# Research: sources/linux/lib/find_bit.c

## Purpose

`find_bit.c` implements generic bitmap search helpers for architectures that do not provide optimized versions, plus common helpers such as clump and random set-bit selection.

## Important APIs and Data Structures

- `FIND_FIRST_BIT`, `FIND_NEXT_BIT`, and `FIND_NTH_BIT` are macro engines over word fetch expressions.
- `_find_first_bit()`, `_find_first_zero_bit()`, `_find_next_bit()`, and `_find_next_zero_bit()` scan single bitmaps.
- `_find_first_and_bit()`, `_find_next_and_bit()`, `_find_next_andnot_bit()`, and `_find_next_or_bit()` scan bitmap combinations.
- `__find_nth_bit()` and variants find the nth matching set bit.
- `_find_last_bit()`, `find_next_clump8()`, little-endian big-endian helpers, and `find_random_bit()` provide specialized searches.

## Control Flow

The first/next macros iterate by machine word, mask the first word for start offsets, skip zero words, and return `size` if no match is found. Nth-bit search subtracts each word's population count until the desired bit is inside the current word, then uses `fns()`. Last-bit search starts from the last populated word and moves backward. Big-endian little-endian helpers apply `swab` before bit selection. `find_random_bit()` counts set bits, returns `size` for none, uses first-bit for one, and otherwise selects a random nth set bit.

## Dependencies

The file depends on bitmap masks and accessors, bit scan primitives such as `__ffs()` and `__fls()`, hweight helpers, byte swapping, random number helpers, and exported symbol support.

## Integration Points

These functions back public bitmap APIs when architecture-specific inline or assembly implementations are absent. Kernel allocators, schedulers, masks, and drivers use these search helpers broadly through the bitops/bitmap headers.

## Risks

Correctness depends on precise boundary masking for non-word-aligned sizes and starts. Callers must treat a return value greater than or equal to size as not found. Endianness-specific helpers only compile under `__BIG_ENDIAN`. `find_random_bit()` depends on a stable bitmap while it counts and selects.

## Test and Build Signals

Signals include all-zero/all-one bitmaps, unaligned sizes, start offsets at boundaries, combined bitmap operations, nth-bit out-of-range behavior, big-endian little-endian scans, `find_next_clump8()` values, and `find_random_bit()` returning only set bits or `size`.
