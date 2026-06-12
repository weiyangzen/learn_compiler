# Research: sources/linux/fs/xfs/xfs_rmap_item.c

## Purpose
`xfs_rmap_item.c` implements reverse mapping update intent/done log items and deferred operation callbacks. It logs RUI intents, completes them with RUD items, and replays unfinished reverse mapping updates during log recovery.

## Important APIs/Data Structures
- `xfs_rui_init`, `xfs_rui_item_format`, `xfs_rui_release`, and `xfs_rui_item_ops` implement RUI allocation, formatting, matching, unpin, and release.
- `xfs_rud_item_format`, `xfs_rud_item_release`, `xfs_rud_item_intent`, and `xfs_rud_item_ops` implement RUD done-item behavior.
- `xfs_rmap_update_log_item` serializes an `xfs_rmap_intent` into `xfs_map_extent`, including owner, fork, unwritten state, operation type, start block, offset, and length.
- `xfs_rmap_update_defer_type` and `xfs_rtrmap_update_defer_type` provide deferred-op callbacks for data and realtime rmap updates.
- `xfs_rui_validate_map`, `xfs_rui_recover_work`, and `xfs_rmap_recover_work` validate and reconstruct recovered rmap work.
- `xlog_rui_item_ops`, `xlog_rtrui_item_ops`, `xlog_rud_item_ops`, and `xlog_rtrud_item_ops` register recovery handlers for data and realtime intent/done item types.

## Control Flow
Normal flow starts in `xfs_rmap_defer_add`, which gets an AG or realtime-group intent reference and queues the work on the appropriate defer type. Intent creation allocates an RUI, optionally sorts items by group number, and logs every map extent. Finish callbacks call `xfs_rmap_finish_one`, clean up any btree cursor, and free the queued intent. Recovery copies logged RUI formats into in-core log items, validates flags, owners, file offsets, and physical extents, reconstructs `xfs_rmap_intent` entries, allocates a recovery transaction, and finishes deferred work.

## Dependencies
This file depends on log item infrastructure, deferred operations, transaction reservations, rmap btree update helpers, AG and realtime group references, btree cursor cleanup, log recovery, tracing, and corruption reporting.

## Integration Points
Rmap updates from allocation and bmap manipulation flow through this deferred infrastructure. Log recovery uses the exported item ops to find incomplete RUIs and cancel completed ones through RUD records. Realtime rmap support is conditional on `CONFIG_XFS_RT` and uses separate item types.

## Risks
Rmap metadata is fundamental to reverse ownership verification, so recovery validation must reject invalid owner ids, file extents, flags, and start blocks. Data and realtime updates must remain separated to avoid incompatible lock ordering. CUI/RUI-style reference handling depends on paired unpin and done-item release events; mistakes can leak intents or free them early.

## Test/Build Signals
Signals include crash recovery between RUI and RUD, rmapbt stress during allocation/free/remap, invalid log item format tests, realtime rmap recovery with `CONFIG_XFS_RT`, and successful build of realtime-disabled fallback recovery handlers.
