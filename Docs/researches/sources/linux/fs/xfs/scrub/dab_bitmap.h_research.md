# Research: sources/linux/fs/xfs/scrub/dab_bitmap.h

## Purpose
`dab_bitmap.h` provides a small type-checked wrapper around `xbitmap32` for directory/attribute block numbers (`xfs_dablk_t`). It prevents callers from mixing DA block numbers with unrelated integer domains while reusing the generic 32-bit bitmap implementation.

## Important APIs/Data Structures
- `struct xdab_bitmap` wraps `struct xbitmap32`.
- `xdab_bitmap_init()` and `xdab_bitmap_destroy()` manage bitmap lifetime.
- `xdab_bitmap_set()` records a DA block range.
- `xdab_bitmap_test()` queries a DA block and returns the covered length.

## Control Flow
The helpers are inline pass-throughs. Callers initialize the wrapper, set ranges by DA block number and extent length, test for membership, and destroy the underlying bitmap when done.

## Dependencies
The header depends on `xbitmap32` and XFS DA block/extent types. It does not include policy or allocation decisions beyond those inherited from `xbitmap32`.

## Integration Points
DA scrub or repair code can use this wrapper when tracking directory/attribute block ranges, especially when differentiating directory logical address spaces from filesystem block or file-offset bitmaps.

## Risks
The wrapper is only type documentation at C compile time; it cannot prevent all unit mistakes if callers cast values first. Range size remains limited to the `xbitmap32` address space, matching DA block number expectations.

## Test/Build Signals
Compile coverage ensures the inline wrappers match `xbitmap32` signatures. Functional signals are indirect: DA bitmap users should correctly set and find ranges without truncation or type mismatch warnings.
