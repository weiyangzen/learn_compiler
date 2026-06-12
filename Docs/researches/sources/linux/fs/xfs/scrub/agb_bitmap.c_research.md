# Research: sources/linux/fs/xfs/scrub/agb_bitmap.c

## Purpose
This file implements scrub helpers for recording allocation-group block numbers of btree blocks in a typed bitmap. It supports collecting all blocks of a btree or only the cursor path during a btree walk.

## Important APIs/Data Structures
- `xagb_bitmap_set_btblocks` visits every block in a btree and records its AG block number in `struct xagb_bitmap`.
- `xagb_bitmap_set_btcur_path` records buffers on the current cursor path from leaf toward root while the cursor points at first records in each level.
- `xagb_bitmap_visit_btblock` is the visitor callback that converts a btree buffer disk address to fsblock and then AG block.
- `struct xagb_bitmap` wraps `struct xbitmap32` as declared in `agb_bitmap.h`.

## Control Flow
`xagb_bitmap_set_btblocks` delegates traversal to `xfs_btree_visit_blocks` with `XFS_BTREE_VISIT_ALL`. The cursor-path helper loops upward from level 0 while `bc_levels[i].ptr == 1`; this records a block only when the walk reaches a block for the first time in left-to-right btree order. The visitor ignores levels without a buffer and otherwise sets one AG block in the bitmap.

## Dependencies
The file depends on btree cursor internals, buffer disk-address access, block conversion macros, and the generic 32-bit bitmap implementation used by scrub.

## Integration Points
Scrub code can use these helpers to account for btree blocks already seen, compare metadata ownership, or exclude btree blocks from other AG block sets. It is specific to per-AG btrees because it converts to `xfs_agblock_t`.

## Risks
The cursor-path optimization assumes left-to-right traversal from query-all style walkers. Using it with a different cursor movement pattern can miss blocks. It ignores null buffers, so callers must ensure cursor levels are materialized when needed. Conversion assumes the buffer belongs to the same AG context being scrubbed.

## Test/Build Signals
Signals include scrub tests for btree block accounting, bitmap set counts for multi-level btrees, and metadata cross-reference tests that depend on accurate AG block collection.
