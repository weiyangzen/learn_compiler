# Research: sources/linux/fs/xfs/xfs_bmap_item.c

## Purpose
`xfs_bmap_item.c` implements logged bmap update intent and done items (`BUI`/`BUD`) for deferred extent map/unmap operations and crash recovery replay.

## Important APIs/Data Structures
- `xfs_bui_cache` and `xfs_bud_cache` allocate bmap intent and done log items.
- `struct xfs_bui_log_item` records one bmap update intent and maintains log/AIL references.
- `struct xfs_bud_log_item` records completion of a BUI.
- `xfs_bmap_defer_add` queues a bmap intent into the transaction defer framework.
- `xfs_bui_log_space` and `xfs_bud_log_space` calculate log reservation space.
- `xfs_bmap_update_defer_type` registers create/done/finish/cancel/recover/relog callbacks.
- `xlog_bui_item_ops` and `xlog_bud_item_ops` register log recovery handlers.

## Control Flow
Normal operation creates a BUI intent, optionally sorts intents by inode, logs extent owner/start/length/type/fork/realtime/unwritten flags, and later creates a BUD done item tied to the BUI id. Queueing a map intent takes a group intent reference and pre-charges `i_delayed_blks`; canceling reverses that and drops references. Finishing calls `xfs_bmap_finish_one`, returns `-EAGAIN` when an unmap has remaining blocks, and frees completed state.

Recovery validates that exactly the supported number of extents is present, checks operation flags, inode number, file offset, length, and fsblock or realtime block range, reconstructs an `xfs_bmap_intent`, allocates a truncate-style transaction, locks and joins the inode, extends in-core extent capacity, finishes the recovered intent, commits captured deferred work, and releases the inode.

## Dependencies
The implementation depends on XFS deferred ops, log/AIL item infrastructure, bmap finish helpers, inode recovery lookup, group intent references, realtime group detection, extent verification, transaction reservations, and log recovery parsing.

## Integration Points
Extent manipulation code queues bmap intents through `xfs_bmap_defer_add`. The generic defer engine invokes callbacks to log and finish bmap work. Recovery uses the BUI/BUD item ops to replay incomplete bmap updates after crash.

## Risks
Intent reference counts must handle races between log unpin and done item release. Map intents pre-charge delayed blocks and must always cancel or finish to avoid accounting drift. Group intent references must span transaction rolls. This snapshot shows an apparent duplicate `xfs_irele(ip)` in recovery and other formatting anomalies, which are correctness/build signals to verify.

## Test/Build Signals
Tests should cover map and unmap deferred operations, unwritten and attr fork flags, realtime extents, transaction rolling with partial unmaps, cancellation, relogging, crash recovery with BUI only, and BUD cancellation. Build and static-analysis passes should inspect the visible duplicate release pattern.
