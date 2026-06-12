# Research: sources/linux/fs/xfs/scrub/newbt.h

## Purpose
`newbt.h` declares the online repair staging API for newly rebuilt btrees.

## Important APIs/Data Structures
`struct xrep_newbt_resv` records reserved extent list linkage, per-AG reference, autoreap state, AG block number, length, and used count. `struct xrep_newbt` records scrub context, optional custom allocator, reservation list, fake AG or inode root, owner info, bulk-load geometry, allocation hint, and AG reservation type.

## Control Flow
Callers initialize a staging object for AG, inode, metadir inode, or bare use; allocate or add extents; feed blocks to btree bulk-load with `xrep_newbt_claim_block`; then either commit or cancel. `xrep_newbt_unused_blocks` reports remaining reserved capacity.

## Dependencies
The header depends on XFS allocation arguments, owner info, fake btree roots, list heads, and AG reservation types supplied by XFS repair users.

## Integration Points
Any repair code rebuilding a btree can use this common allocator/reservation layer. The `bload` member is filled by repair-specific get-record and claim-block callbacks before calling XFS bulk-load helpers.

## Risks
Callers own the lifecycle: failure to commit or cancel leaks in-core reservations and possibly disk reservations. The custom allocator must honor `xfs_alloc_arg` constraints and the supplied allocation hint.

## Test/Build Signals
Compile coverage should include per-AG and inode-fork repair users. Runtime tests should validate initialization modes, block claiming, unused-block accounting, and cleanup after both success and failure.
