# Research: sources/linux/fs/xfs/xfs_bmap_item.h

## Purpose
`xfs_bmap_item.h` defines in-core BUI/BUD log item structures and exports helpers for logged bmap update intents.

## Important APIs/Data Structures
- `XFS_BUI_MAX_FAST_EXTENTS` currently fixes a BUI to one fast-path extent.
- `struct xfs_bui_log_item` embeds an XFS log item, reference count, next-extent counter, and log format.
- `xfs_bui_log_item_sizeof` calculates allocation size for variable-length BUI formats.
- `struct xfs_bud_log_item` embeds the BUD log item and pointer to the completed BUI.
- `xfs_bmap_defer_add` queues a bmap intent.
- `xfs_bui_log_space` and `xfs_bud_log_space` expose log reservation sizing.

## Control Flow
The header documents the intent/done transaction pattern: BUI items are logged in the first transaction of a rolled sequence, BUD items are logged when associated bmbt updates are done, and recovery replays BUI work lacking a matching BUD.

## Dependencies
It depends on XFS log format definitions, atomic counters, `struct xfs_log_item`, and `struct xfs_bmap_intent` defined elsewhere.

## Integration Points
Bmap update code and transaction reservation code include this header to queue work and size log reservations. Log item initialization uses the exported caches declared here.

## Risks
The header hard-codes one fast extent; all implementation and recovery validation assume that shape. Future expansion must update log sizing, validation, and defer batching together.

## Test/Build Signals
Compile bmap intent users and reservation calculators. Runtime tests should check that every logged BUI gets a matching BUD on successful operations and that recovery replays unmatched BUIs.
