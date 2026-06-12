# Research: sources/linux/fs/xfs/scrub/rgb_bitmap.h

## Purpose
This header provides a thin, type-oriented bitmap wrapper for realtime group block numbers (`xfs_rgblock_t`). It lets scrub and repair code manipulate rtgroup-local block ranges with the existing 32-bit bitmap implementation.

## Important APIs/Data Structures
`struct xrgb_bitmap` wraps `struct xbitmap32`. Inline helpers are `xrgb_bitmap_init`, `xrgb_bitmap_destroy`, `xrgb_bitmap_set`, and `xrgb_bitmap_walk`.

## Control Flow
There is no complex control flow. Callers initialize the wrapper, set typed rtgroup block ranges, walk set regions through an `xbitmap32_walk_fn`, and destroy storage when done.

## Dependencies
The header depends on the generic scrub bitmap types, including `xbitmap32`, and XFS realtime group block typedefs. It assumes ranges fit in 32-bit bitmap coordinates.

## Integration Points
Realtime rmap repair uses this wrapper to collect rtgroup-local CoW and metadata regions before emitting rmap records. It keeps those call sites distinct from AG block and filesystem block bitmap wrappers.

## Risks
The wrapper does not add validation beyond the underlying bitmap. Callers remain responsible for passing valid rtgroup-local ranges and lengths.

## Test/Build Signals
Build failures would show missing bitmap or realtime block type definitions. Runtime signals are propagated from `xbitmap32_set` and `xbitmap32_walk`, usually allocation or callback errors.
