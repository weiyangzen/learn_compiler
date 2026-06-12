# Research: sources/linux/drivers/gpu/drm/i915/selftests/i915_random.c

## Purpose
Implements deterministic pseudo-random helpers shared by i915 selftests for shuffling, random ordering, and aligned random address selection.

## Important APIs/Data Structures
- `i915_prandom_u64_state()`: composes two `prandom_u32_state()` calls into a 64-bit value.
- `i915_prandom_shuffle()`: Fisher-Yates shuffle for fixed-size elements using a stack swap buffer.
- `i915_random_order()` / `i915_random_reorder()`: allocate and shuffle integer index orders.
- `igt_random_offset()`: choose an aligned offset for a range and length.

## Control Flow
Shuffle helpers validate element size/count, then swap from the end of the array toward the front using bounded random indices. `i915_random_order()` initializes `[0..count)` and delegates to reorder. `igt_random_offset()` asserts the requested range is valid, chooses a random value modulo the aligned usable span, and rounds the final address up to alignment.

## Dependencies
Uses Linux `prandom`, allocation helpers, bit/math helpers, and `range_overflows()`/alignment utilities via `i915_utils` and the corresponding header.

## Integration Points
Used throughout selftests that randomize allocation, engine, VMA, and memory-region traversal order while preserving reproducibility from `i915_selftest.random_seed`.

## Risks
`i915_prandom_shuffle()` only supports element sizes up to its 128-byte stack buffer and counts fitting in `u32`. `igt_random_offset()` uses `BUG_ON()` for invalid range assumptions, so callers must prevalidate range/length/alignment.

## Test/Build Signals
Build failures indicate random helper signature drift. Runtime failures usually surface in caller tests as deterministic failures under a logged `st_random_seed`.
