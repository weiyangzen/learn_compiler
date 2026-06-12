# Research: sources/linux/include/linux/bitmap.h

## Purpose
`bitmap.h` provides the kernel's typed operations over bit arrays stored as `unsigned long` words. It sits above single-word bit operations and exposes allocation, copying, comparison, logical operations, search, remapping, region allocation, scatter/gather, and packed value read/write helpers.

## Important APIs/Data Structures
- Allocation helpers: `bitmap_alloc()`, `bitmap_zalloc()`, node variants, `bitmap_free()`, and device-managed `devm_bitmap_alloc()` / `devm_bitmap_zalloc()`.
- Core operations: `bitmap_copy()`, `bitmap_copy_clear_tail()`, `bitmap_and()`, `bitmap_or()`, `bitmap_xor()`, `bitmap_andnot()`, `bitmap_complement()`, `bitmap_equal()`, `bitmap_empty()`, `bitmap_full()`, `bitmap_weight()`.
- Range helpers: `bitmap_set()`, `bitmap_clear()`, `bitmap_find_next_zero_area()`, `bitmap_release_region()`, `bitmap_allocate_region()`, `bitmap_find_free_region()`.
- Mapping helpers: `bitmap_remap()`, `bitmap_bitremap()`, `bitmap_onto()`, `bitmap_fold()`, `bitmap_scatter()`, `bitmap_gather()`.
- Conversion helpers: `bitmap_from_arr32()`, `bitmap_to_arr32()`, `bitmap_from_arr64()`, `bitmap_to_arr64()`, and `BITMAP_FROM_U64()`.
- Bitfield helpers: `bitmap_read()`, `bitmap_write()`, `bitmap_get_value8()`, and `bitmap_set_value8()`.

## Control Flow
Most public inline wrappers fast-path small constant bitmaps with direct word operations or `memcpy()` / `memcmp()` and fall back to out-of-line `__bitmap_*` functions for arbitrary sizes. Range operations compute first and last word masks, update middle words in loops, and preserve unused tail bits where callers require clean trailing state. Region allocation scans for an aligned free region, tests conflict with `bitmap_find_next_zero_area()`, then marks or clears the range.

## Dependencies
This header depends on `linux/bitops.h`, `linux/find.h`, `linux/align.h`, `linux/string.h`, `linux/bitmap-str.h`, and basic kernel types. It relies on `BITS_PER_LONG`, endian conditionals, and word-mask macros such as `BITMAP_FIRST_WORD_MASK()` and `BITMAP_LAST_WORD_MASK()`.

## Integration Points
Subsystems use these helpers to represent CPU masks, resource maps, hardware queues, allocation maps, feature sets, and sparse capability vectors. The block headers in this work item indirectly rely on the same bit infrastructure through queue flags, tag bitmaps, and `sbitmap`-based allocation.

## Risks
The main risk is incorrect handling of non-word-aligned tails: callers often assume unused bits beyond `nbits` are ignored or cleared according to the specific helper. Another risk is mixing atomic single-bit operations with non-atomic bitmap bulk updates without external locking. Endianness and 32-bit versus 64-bit word conversion paths also need care when exporting bitmap contents.

## Test/Build Signals
Build coverage should include both 32-bit and 64-bit configurations, little- and big-endian conversions if available, and users of `CONFIG_NUMA` or device-managed allocations. Runtime signals include successful bitmap selftests, no KASAN/KMSAN findings in bitmap users, and no resource allocation leaks from region helpers.
