# Research: sources/linux/fs/xfs/scrub/bitmap.c

## Purpose
This file implements sparse 64-bit and 32-bit interval bitmaps for scrub and repair. They track runs of set bits using Linux interval trees and support range set, clear, subtraction, walk, membership, and weight operations.

## Important APIs and Data Structures
- `struct xbitmap64_node` and `struct xbitmap32_node` represent intervals with start, last, rb node, and subtree last fields.
- `xbitmap64_*` and `xbitmap32_*` provide parallel APIs for 64-bit and 32-bit keys.
- `INTERVAL_TREE_DEFINE` generates tree insertion, removal, and interval lookup helpers.
- Walk callbacks use `xbitmap64_walk_fn` or `xbitmap32_walk_fn`.

## Control Flow
Initialization sets an empty cached rb root. `set` checks for an already-covered range, clears overlapping intervals, merges adjacent left and right intervals when possible, or inserts a new node. `clear` splits, shrinks, or removes overlapping intervals. `disunion` walks a subtraction bitmap and clears each range from the target. `walk`, `hweight`, `empty`, `test`, and `count_set_regions` inspect ordered interval nodes without mutation.

## Dependencies
The implementation depends on Linux rb trees, `interval_tree_generic.h`, XFS scrub allocation flags, and small XFS allocation wrappers such as `kmalloc_obj`.

## Integration Points
Typed wrappers such as `agino_bitmap.h` and repair-specific block bitmap headers build on these primitives. Repair code uses them to track old metadata blocks, inferred free regions, unlinked inode sets, and reaping candidates.

## Risks
The code assumes nonzero lengths; `start + len - 1` can underflow or overflow if callers pass invalid ranges. Walkers must not mutate the bitmap while iterating. Memory allocation during splits or insertions can fail after partial mutation in some paths, so callers must propagate errors.

## Test and Build Signals
Useful tests include setting overlapping and adjacent ranges, clearing middle/left/right/full overlaps, subtracting one bitmap from another, testing holes versus set runs, and counting regions. Build coverage requires interval tree macro generation for both integer widths.
