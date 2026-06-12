# Research: sources/linux/fs/xfs/scrub/rtb_bitmap.h

## Purpose
This header provides a type-oriented bitmap wrapper for global realtime block numbers (`xfs_rtblock_t`). It adapts the generic 64-bit scrub bitmap to realtime block range users.

## Important APIs/Data Structures
`struct xrtb_bitmap` wraps `struct xbitmap64`. Inline helpers initialize, destroy, set ranges, and walk set extents through `xbitmap64` APIs.

## Control Flow
Callers create the bitmap, add realtime block ranges with `xrtb_bitmap_set`, walk the set ranges with a callback, and destroy the bitmap. There is no branching beyond the delegated generic bitmap functions.

## Dependencies
The wrapper depends on the generic scrub bitmap implementation and realtime block typedefs. It uses 64-bit coordinates, unlike the rtgroup-local `xrgb_bitmap` wrapper.

## Integration Points
This header is available to realtime scrub and repair code that needs global rtblock range tracking. In this file subset, the rtgroup-local wrapper is more prominent for rtrmap repair.

## Risks
No range validation is performed locally. Incorrect conversion between global rtblocks and rtgroup blocks must be caught by callers.

## Test/Build Signals
Compile-time type availability is the primary build signal. Runtime errors are whatever `xbitmap64_set` or `xbitmap64_walk` returns.
