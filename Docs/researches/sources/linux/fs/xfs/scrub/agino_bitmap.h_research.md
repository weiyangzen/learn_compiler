# Research: sources/linux/fs/xfs/scrub/agino_bitmap.h

## Purpose
This header provides a type-oriented wrapper around the 32-bit scrub bitmap for per-AG inode numbers (`xfs_agino_t`). It prevents callers from manually reaching into generic bitmap storage when tracking AG inode ranges.

## Important APIs and Data Structures
- `struct xagino_bitmap` embeds `struct xbitmap32`.
- `xagino_bitmap_init` and `xagino_bitmap_destroy` forward lifecycle calls.
- `xagino_bitmap_set`, `xagino_bitmap_clear`, `xagino_bitmap_test`, and `xagino_bitmap_walk` forward range operations to the 32-bit bitmap implementation.

## Control Flow
All functions are static inline wrappers. Callers initialize the bitmap, set or clear AG inode ranges, optionally test a range and receive the length of the current state, walk set ranges with an `xbitmap32_walk_fn`, and destroy the backing interval tree.

## Dependencies
The header depends on `scrub/bitmap.h` and on XFS typedefs for `xfs_agino_t`. The actual storage and algorithms live in `bitmap.c`.

## Integration Points
`agheader_repair.c` uses this wrapper while rebuilding AGI unlinked inode buckets. Other scrub/repair code can use it wherever per-AG inode number ranges need compact interval tracking.

## Risks
The wrapper does not add range validation beyond the generic 32-bit bitmap implementation. Callers must avoid concurrent mutation during walks and must pass lengths that do not overflow the underlying 32-bit interval arithmetic.

## Test and Build Signals
Compile coverage is the primary signal because all functions are inline. Runtime confidence comes indirectly from AGI/iunlink repair tests that set, clear, test, and walk per-AG inode ranges.
