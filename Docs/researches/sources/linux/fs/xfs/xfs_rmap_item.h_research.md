# Research: sources/linux/fs/xfs/xfs_rmap_item.h

## Purpose
`xfs_rmap_item.h` defines in-core log item structures and public helpers for deferred reverse mapping btree updates. RUI/RUD items make rmap map, unmap, convert, allocation, and free operations recoverable across rolled transactions and crashes.

## Important APIs/Data Structures
- `XFS_RUI_MAX_FAST_EXTENTS` sets the fast slab allocation threshold for RUI intent items.
- `struct xfs_rui_log_item` stores the log item header, reference count, next extent index, and variable `xfs_rui_log_format`.
- `xfs_rui_log_item_sizeof` computes variable allocation size for an RUI with `nr` extents.
- `struct xfs_rud_log_item` stores a done item linked to the originating RUI and its `xfs_rud_log_format`.
- `xfs_rui_cache` and `xfs_rud_cache` are implementation-owned slab caches.
- Public helpers include `xfs_rmap_defer_add`, `xfs_rui_log_space`, and `xfs_rud_log_space`.

## Control Flow
The header describes the crash contract: an RUI is logged before a series of rmap btree updates, and an RUD is logged with the transaction that completes the update. If a crash leaves an RUI without an RUD, log recovery replays the rmap update intent.

## Dependencies
The header relies on XFS log format structures (`xfs_rui_log_format`, `xfs_rud_log_format`, `xfs_map_extent`), `struct xfs_log_item`, transactions, mount types, and kernel slab cache declarations supplied by implementation includes.

## Integration Points
`xfs_rmap_item.c` implements these declarations and registers recovery handlers. Allocation, bmap, reflink, and metadata update paths schedule reverse mapping changes that eventually call `xfs_rmap_defer_add`.

## Risks
Rmap intents encode owner, logical offset, fork, unwritten state, physical block, length, and operation type. A mismatch between encoding and recovery reconstruction can corrupt owner metadata. Variable-sized log format sizing must remain consistent with on-disk format helpers.

## Test/Build Signals
Signals include build coverage of rmap intent logging, recovery of incomplete rmap updates, transaction roll tests involving bmap and allocation changes, and runtime coverage of both fast and heap allocated RUI sizes.
