# Research: sources/linux/fs/xfs/xfs_exchmaps_item.c

## Purpose
Implements XFS file mapping exchange intent/done log items, deferred operation integration, recovery, relogging, and cancellation for exchange-range operations.

## Important APIs/Data Structures
Defines `xfs_xmi_cache` and `xfs_xmd_cache`. `struct xfs_xmi_log_item` records an exchange intent, and `struct xfs_xmd_log_item` records completion. Local item ops include `xfs_xmi_item_ops` and `xfs_xmd_item_ops`. The defer type `xfs_exchmaps_defer_type` provides create intent, create done, finish, cancel, abort, recover work, and relog callbacks. Public `xfs_exchmaps_defer_add` queues an exchange intent.

## Control Flow
Normal execution creates an XMI from one `xfs_exchmaps_intent`, logs inode numbers/generations, offsets, block count, sizes, and flags, then creates an XMD tied to the XMI when work is completed. Finishing calls `xfs_exchmaps_finish_one`; `-EAGAIN` keeps the intent queued for later progress. Recovery validates feature/fields/inodes/ranges, reopens both inodes by handle, estimates resources, recreates an incore intent, allocates a transaction, locks both inodes, performs setup, finishes deferred work, and captures/commits follow-up work. XMD recovery releases matching XMI intents from the AIL.

## Dependencies
Depends on exchange-range logic, deferred ops, transactions, log recovery, inode cache/handle recovery, bmap/reflink helpers, transaction reservations, error reporting, and tracepoints.

## Integration Points
Used by exchange mapping operations to make multi-transaction file mapping swaps recoverable. Integrates with generic intent recovery and AIL matching through intent IDs.

## Risks
Recovery depends on inode generation validation to avoid replaying against reused inodes. Feature and flag validation must reject unsupported log records. Reference counts coordinate XMI lifetime across log unpin, AIL, XMD, abort, and recovery paths.

## Test/Build Signals
Signals include successful exchange-range operations across transaction rolls, crash recovery completing or cancelling XMIs, tracepoints, and corruption errors for invalid recovered formats.
