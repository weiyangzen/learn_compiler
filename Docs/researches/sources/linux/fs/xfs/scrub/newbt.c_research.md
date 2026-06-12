# Research: sources/linux/fs/xfs/scrub/newbt.c

## Purpose
`newbt.c` manages block reservations and fake roots for rebuilding XFS btrees during online repair. It supports per-AG btrees, inode fork btrees, metadir inode btrees, and bare caller-managed staging.

## Important APIs/Data Structures
The central type is `struct xrep_newbt`, with a reservation list, fake root union, owner info, bulk-load geometry, allocation hint, reservation type, and optional allocator hook. `struct xrep_newbt_resv` tracks each reserved extent, autoreap state, AG, length, and used block count. Public functions include initialization variants, `xrep_newbt_alloc_blocks`, `xrep_newbt_add_extent`, `xrep_newbt_claim_block`, `xrep_newbt_commit`, `xrep_newbt_cancel`, and `xrep_newbt_unused_blocks`.

## Control Flow
Initialization sets owner, hint, reservation type, bulk-load dirty limit, and slack. Allocation reserves extents near a hint for AG or file-backed rebuilds, attaches autoreap protection, stores extents, advances hints, and finishes deferred ops. Bulk loaders call `xrep_newbt_claim_block` to consume reserved blocks in order and fill btree pointers. Commit frees unused reservation tails; cancel frees the whole reservation through autoreap paths.

## Dependencies
This file depends on XFS allocator, deferred frees, rmap owner info, btree staging/bulk-load APIs, scrub transaction rolling, per-AG references, and inode fork cache allocation.

## Integration Points
Repair modules such as inode allocation btree rebuilds use this to stage new trees before committing roots. Inode fork btree repair can use fake ifork roots and later swap them into the inode.

## Risks
Reservation cleanup must be exact to avoid leaks or freeing committed btree blocks. Low-space slack tuning changes btree shape. Allocation hints must stay within the relevant AG or filesystem.

## Test/Build Signals
Tests should cover AG and file allocations, custom allocator hooks, ENOSPC rollback, commit unused-block freeing, cancel autoreap, block claiming pointer formats, low-space slack, and shutdown cleanup behavior.
