# Research: sources/linux/lib/bitmap.c

## Purpose
`bitmap.c` provides core operations for Linux bitmaps: comparison, Boolean operations, shifts, set/clear ranges, remapping, allocation, and conversion between bitmap and fixed-width integer arrays.

## Important APIs and Data Structures
- Boolean and transform helpers: `__bitmap_equal()`, `__bitmap_or_equal()`, `__bitmap_complement()`, shifts, `bitmap_cut()`, `__bitmap_and()`, `__bitmap_or()`, `__bitmap_xor()`, `__bitmap_andnot()`, and `__bitmap_replace()`.
- Query helpers: `__bitmap_intersects()`, `__bitmap_subset()`, weight variants, and `bitmap_find_next_zero_area_off()`.
- Mapping helpers: `bitmap_remap()`, `bitmap_bitremap()`, and NUMA-only `bitmap_onto()`/`bitmap_fold()`.
- Allocation helpers: `bitmap_alloc()`, `bitmap_zalloc()`, node-aware variants, devm variants, and `bitmap_free()`.
- Array conversion helpers: `bitmap_from_arr32()`, `bitmap_to_arr32()`, `bitmap_from_arr64()`, and `bitmap_to_arr64()` depending on word size.

## Control Flow
Most operations loop over full `unsigned long` words and explicitly mask the final partial word when a result must ignore unused bits. Range set/clear builds first/last word masks and then fills whole words. Remapping computes ordinal positions in the source map and maps them through the target map. Allocation helpers calculate `BITS_TO_LONGS(nbits)` and use regular, NUMA, or devres-managed allocation.

## Dependencies
The file depends on `linux/bitmap.h`, bit operations, hweight helpers, device devres, slab allocation, and endian/word-size configuration.

## Integration Points
This is a core library used throughout CPU masks, memory masks, device drivers, allocators, and subsystem policy code. Text conversion is split into `bitmap-str.c`.

## Risks
- Many operations intentionally leave unused tail bits unspecified; callers must use APIs that mask tails when comparing or counting.
- In-place remaps/onto/fold are explicitly unsupported and return early.
- Alignment arithmetic in `bitmap_find_next_zero_area_off()` assumes a power-of-two-style mask contract.
- The listed source contains duplicated lines in `__bitmap_subset()` and the `bitmap_onto()` signature that appear to be compile blockers if present literally.

## Test/Build Signals
- Kernel bitmap tests should cover partial last words, zero-sized and one-bit maps, range set/clear across word boundaries, shifts larger than a word, and remap/fold behavior.
- Build with 32-bit and 64-bit word sizes, big-endian configurations, NUMA enabled/disabled, and devres users.
- Compile checks should catch the apparent duplicate-line syntax defects in this subset.
