# Research: sources/linux/tools/lib/bitmap.c

## Purpose
This file ports core Linux bitmap helper implementations into `tools/lib`, providing bitset weight, logical operations, range set/clear, comparison, subset/intersection checks, and compact list formatting.

## Important APIs/Data Structures
- Operates on `unsigned long *` bitmaps with bit counts passed explicitly.
- Functions include `__bitmap_weight`, `__bitmap_or`, `bitmap_scnprintf`, `__bitmap_and`, `__bitmap_equal`, `__bitmap_intersects`, `__bitmap_set`, `__bitmap_clear`, `__bitmap_andnot`, `__bitmap_subset`, and `__bitmap_xor`.
- Uses macros/helpers from `<linux/bitmap.h>` such as `BITS_PER_LONG`, `BITS_TO_LONGS`, `BIT_WORD`, `BITMAP_LAST_WORD_MASK`, `BITMAP_FIRST_WORD_MASK`, `find_first_bit`, `find_next_bit`, `hweight_long`, and `scnprintf`.

## Control Flow
- Word-wise operations iterate over full words and apply a masked final partial word when `bits` is not word-aligned.
- Range set/clear calculates the first-word mask, consumes whole words, then masks the final partial word.
- `bitmap_scnprintf()` walks set bits, coalesces contiguous ranges, and formats comma-separated single bits or ranges.

## Dependencies
- Linux tools bitmap compatibility header `<linux/bitmap.h>` and its dependent bit operation helpers.
- Caller must provide correctly sized bitmap storage for `BITS_TO_LONGS(bits)` words.

## Integration Points
- Provides userspace tools with kernel-compatible bitmap semantics and formatting.
- Used wherever Linux tools need CPU masks, event masks, or other compact bitsets.

## Risks
- No argument validation; invalid `bits`, `start`, or `len` can produce out-of-bounds access.
- `bitmap_scnprintf()` assumes `size - ret` remains meaningful; if `ret` exceeds `size`, unsigned size arithmetic depends on `scnprintf` behavior.
- Overlapping source/destination semantics are not explicitly documented for all logical operations.

## Test/Build Signals
- Unit tests should compare against expected masks for word-aligned and non-word-aligned bit counts.
- Formatting tests should cover empty maps, singleton bits, contiguous ranges, separated ranges, and truncated output buffers.
- Build depends on the tools copy of Linux bitmap headers and bitops implementations.
