# Research: sources/linux/fs/xfs/scrub/fsb_bitmap.h

## Purpose
`fsb_bitmap.h` provides a thin type-safe wrapper around `xbitmap64` for bitmaps keyed by `xfs_fsblock_t` filesystem block numbers.

## Important APIs/Data Structures
`struct xfsb_bitmap` embeds `struct xbitmap64 fsbitmap`. Inline helpers are `xfsb_bitmap_init`, `xfsb_bitmap_destroy`, `xfsb_bitmap_set`, and `xfsb_bitmap_walk`.

## Control Flow
Users initialize the wrapper, add filesystem block ranges with `xfsb_bitmap_set(start, len)`, walk accumulated ranges with an `xbitmap64_walk_fn`, and destroy the wrapper. All storage and range coalescing behavior is delegated to the generic 64-bit bitmap implementation.

## Dependencies
The header depends on the generic scrub bitmap layer defining `xbitmap64`, `xbitmap64_init`, `xbitmap64_destroy`, `xbitmap64_set`, and `xbitmap64_walk`. It also relies on XFS scalar types `xfs_fsblock_t` and `xfs_filblks_t`.

## Integration Points
Repair or scrub code that tracks filesystem-wide block ranges can include this header to avoid passing raw integer keys to `xbitmap64` directly. It complements AG-block and inode bitmap wrappers elsewhere in scrub.

## Risks
The wrapper does not validate block ranges; callers must ensure filesystem block numbers and lengths are valid for their context. Since it is inline-only, misuse will compile if scalar types are assignment-compatible.

## Test/Build Signals
Build coverage is mostly header inclusion and type checking. Runtime confidence comes from callers that set multiple ranges, walk them in order, and verify that destruction releases all `xbitmap64` resources.
