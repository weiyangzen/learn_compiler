# Research: sources/linux/fs/xfs/scrub/off_bitmap.h

## Purpose
This header provides a small type-safe wrapper around `xbitmap64` for file-offset bitmaps using `xfs_fileoff_t` and `xfs_filblks_t`.

## Important APIs/Data Structures
`struct xoff_bitmap` embeds `struct xbitmap64`. Inline helpers include `xoff_bitmap_init`, `xoff_bitmap_destroy`, `xoff_bitmap_set`, and `xoff_bitmap_walk`.

## Control Flow
There is no complex control flow. Callers initialize the bitmap, set file-offset ranges, walk the stored ranges with an `xbitmap64_walk_fn`, and destroy the bitmap.

## Dependencies
The wrapper depends on the generic `xbitmap64` implementation and XFS file block typedefs. It does not include additional repair or scrub state.

## Integration Points
This header exists to make offset bitmap users less error-prone by expressing that ranges are file offsets, not AG blocks, fsblocks, or realtime blocks.

## Risks
The wrapper does not validate offset semantics beyond the underlying bitmap operations. Callers remain responsible for using valid file offsets and lengths.

## Test/Build Signals
Build coverage comes from any scrub component including this header. Runtime behavior is entirely delegated to `xbitmap64` return codes from set and walk operations.
