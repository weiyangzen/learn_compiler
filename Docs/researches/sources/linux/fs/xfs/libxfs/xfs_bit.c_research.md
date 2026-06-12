# Research: sources/linux/fs/xfs/libxfs/xfs_bit.c

## Purpose

This file implements small bitmap scanning helpers used by XFS non-realtime code. The routines test whether a bitmap is empty, count contiguous set bits, and find the next set bit from a starting bit.

## Important APIs/Data Structures

- `xfs_bitmap_empty(uint *map, uint size)` returns 1 if all `size` words are zero and 0 otherwise.
- `xfs_contig_bits(uint *map, uint size, uint start_bit)` counts contiguous one bits starting at `start_bit`; `size` is in words.
- `xfs_next_bit(uint *map, uint size, uint start_bit)` returns the next set bit at or after `start_bit`, or `-1` if there is none or the start is beyond the bitmap.
- The code uses `BIT_TO_WORD_SHIFT`, `NBWORD`, `ffs`, and `ffz` from platform/bit support to translate bit offsets into word offsets and intra-word scans.

## Control Flow

`xfs_bitmap_empty` linearly scans words and exits on the first nonzero word. `xfs_contig_bits` positions to the word containing `start_bit`, masks bits before the starting offset to one so they do not stop the scan, then advances through full words equal to all ones. When it finds a word with a zero bit, it returns the count using `ffz`. `xfs_next_bit` similarly positions to the starting word, masks bits before the start to zero, scans for a nonzero word, and returns the first set bit using `ffs`.

## Dependencies

The file includes `xfs_platform.h`, `xfs_log_format.h`, and `xfs_bit.h`. It depends on platform bit primitives and XFS assertions. It expects bitmap storage as an array of native unsigned integer words.

## Integration Points

The helpers are declared in `xfs_bit.h` for use by other XFS code that needs simple bitmap inspection without embedding scanning logic. They are generic enough for allocation or state maps that use native `uint` words.

## Risks

The APIs take `size` in words, not bytes or bits, so callers can easily pass the wrong unit. `xfs_contig_bits` asserts that `start_bit` is within range, whereas `xfs_next_bit` returns `-1` for out-of-range starts; callers must account for the difference. Native word ordering and bit numbering are assumed consistently with `ffs`/`ffz` behavior.

## Test/Build Signals

Unit-style coverage should include empty maps, single-bit maps, starts at word boundaries, starts inside words, all-ones words, trailing partial logical ranges represented by padded words, and out-of-range starts for `xfs_next_bit`. Debug builds should catch invalid `xfs_contig_bits` starts via assertions.
