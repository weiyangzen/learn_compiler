# Research: sources/linux/fs/xfs/scrub/agb_bitmap.h

## Purpose
This header defines a type-checked allocation-group block bitmap wrapper for scrub code. It provides inline operations over `xfs_agblock_t` ranges and declares helpers for collecting btree blocks.

## Important APIs/Data Structures
- `struct xagb_bitmap` wraps `struct xbitmap32`.
- Inline operations include init, destroy, clear, set, test, disunion, hweight, empty, walk, and count-set-regions.
- `xagb_bitmap_set_btblocks` and `xagb_bitmap_set_btcur_path` are implemented in `agb_bitmap.c`.

## Control Flow
The inline functions simply forward typed AG block arguments to generic `xbitmap32` helpers. Walkers call a supplied `xbitmap32_walk_fn` over set regions.

## Dependencies
The header depends on scrub bitmap infrastructure (`xbitmap32`), XFS AG block and extent length types, and btree cursor declarations from including code.

## Integration Points
Used by scrub and repair code that needs compact sets of AG block ranges while preserving type clarity. The btree collection helpers integrate it with XFS btree cursor traversal.

## Risks
This wrapper does not validate that ranges are inside an AG; callers must validate bounds separately. Since it forwards to `xbitmap32`, allocation failures and range-merging behavior come from the underlying bitmap implementation.

## Test/Build Signals
Signals include bitmap unit-style tests through scrub paths, btree block collection checks, and successful compilation wherever typed AG block bitmaps are used.
