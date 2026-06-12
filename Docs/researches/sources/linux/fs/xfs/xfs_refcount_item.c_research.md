# Research: sources/linux/fs/xfs/xfs_refcount_item.c

## Purpose
`xfs_refcount_item.c` implements refcount update intent/done log items and deferred operation callbacks. It records planned refcount btree updates in CUI log items, completes them with CUD log items, and replays unfinished updates during log recovery.

## Important APIs/Data Structures
- `xfs_cui_init`, `xfs_cui_item_format`, `xfs_cui_release`, and `xfs_cui_item_ops` allocate, format, match, unpin, and release CUI intent items.
- `xfs_cud_item_format`, `xfs_cud_item_release`, `xfs_cud_item_intent`, and `xfs_cud_item_ops` implement CUD done items tied to a CUI.
- `xfs_refcount_update_log_item` copies one `xfs_refcount_intent` into a logged `xfs_phys_extent`.
- `xfs_refcount_update_defer_type` and `xfs_rtrefcount_update_defer_type` provide deferred-op callbacks for data and realtime refcount updates.
- `xfs_cui_validate_phys`, `xfs_cui_recover_work`, and `xfs_refcount_recover_work` validate and replay recovered CUI extents.
- `xlog_cui_item_ops`, `xlog_rtcui_item_ops`, `xlog_cud_item_ops`, and `xlog_rtcud_item_ops` register log recovery handlers.

## Control Flow
Normal deferred flow starts with `xfs_refcount_defer_add`, which attaches a group intent for either an AG or realtime group and queues the item on the correct defer type. When the transaction logs the intent, `create_intent` allocates a CUI, optionally sorts by group, and records each refcount extent. Finishing creates a CUD and calls `xfs_refcount_finish_one` or `xfs_rtrefcount_finish_one`; unfinished increase/decrease work returns `-EAGAIN` to be requeued. Recovery reconstructs an in-core CUI from the logged format, validates every physical extent and operation type, rebuilds defer items, allocates a recovery transaction, and finishes/captures deferred work.

## Dependencies
This file depends on XFS log item infrastructure, deferred operation framework, transaction reservation, refcount btree update helpers, realtime group support, AG/group intent references, btree cursor cleanup, log recovery, tracing, and corruption reporting.

## Integration Points
Reflink, CoW, and bmap paths schedule refcount updates that flow through these deferred operations. Log recovery discovers CUI/CUD records through the exported `xlog_*_item_ops`. Realtime refcount support integrates through `CONFIG_XFS_RT` and separate RT log item types (`XFS_LI_CUI_RT`, `XFS_LI_CUD_RT`).

## Risks
Refcount intents for data and realtime sections must not mix because finishing realtime metadata can lock AGFs for btree allocation. Recovery validation rejects unsupported reflink state, invalid flags, and invalid extents; missed validation could corrupt refcount btrees. Reference counting between CUI unpin and CUD completion is subtle because AIL insertion and release can occur in different orders.

## Test/Build Signals
Signals include log recovery after crashes between CUI and CUD, transaction roll stress during reflink/CoW, realtime refcount recovery with `CONFIG_XFS_RT`, injected corruption in CUI formats, and build coverage of both realtime-enabled and realtime-disabled paths.
