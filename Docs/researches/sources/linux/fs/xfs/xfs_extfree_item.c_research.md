# Research: sources/linux/fs/xfs/xfs_extfree_item.c

## Purpose
This file implements XFS EFI/EFD log items and deferred operation handlers for freeing regular, AGFL, and realtime extents. EFI records an intent to free extents; EFD records completion or cancellation. The code also handles log recovery and intent relogging.

## Important APIs and Data Structures
- `xfs_efi_cache` and `xfs_efd_cache` back fast allocation of small EFI/EFD items.
- `struct xfs_efi_log_item` is reference-counted so AIL insertion and EFD completion can safely race in log ordering.
- `struct xfs_efd_log_item` links to the EFI and records completed extents.
- `xfs_extent_free_defer_add` attaches an extent-free item to the transaction defer mechanism.
- `xfs_extent_free_defer_type`, `xfs_agfl_free_defer_type`, and `xfs_rtextent_free_defer_type` are `struct xfs_defer_op_type` implementations.
- `xlog_efi_item_ops`, `xlog_rtefi_item_ops`, `xlog_efd_item_ops`, and `xlog_rtefd_item_ops` are log recovery handlers.

## Control Flow
EFI creation allocates a variable-sized log item, initializes the log item header, sets the extent count and id, and starts with two references. Intent creation sorts extent-free items by group if requested, logs every extent into the EFI, and returns the EFI log item. Done-item creation allocates an EFD matching the EFI type and expected completion count.

Regular extent completion builds owner information and calls `__xfs_free_extent` unless the item was canceled. If freeing returns `-EAGAIN`, all EFI extents are copied into the EFD so transaction rolling cancels the old intent correctly. AGFL frees read the AGF and call `xfs_free_ag_extent`. Realtime frees lock the target rtgroup and call zone or rtbitmap free helpers. Recovery validates every recovered extent, rebuilds deferred free work, allocates a recovery transaction, finishes the intent, and commits captured deferred operations. EFD recovery finds and releases matching EFI intents from the AIL.

## Dependencies
The file depends on XFS log item infrastructure, AIL management, transaction defer framework, allocation/free code, rmap owner info, realtime allocation, zoned allocation, log recovery, kmem caches, tracepoints, and corruption reporting.

## Integration Points
Extent freeing code creates deferred items through `xfs_extent_free_defer_add`. Transaction defer processing invokes this file's `create_intent`, `create_done`, `finish_item`, `cancel_item`, `recover_work`, and `relog_intent` callbacks. Log recovery registers the EFI/EFD item ops to replay incomplete frees after mount.

## Risks
Reference counting between EFI AIL lifecycle and EFD completion is critical. Recovery must reject invalid extents and prevent mixing realtime and non-realtime extents in one EFI. Transaction rolling needs full EFI-to-EFD copying on `-EAGAIN` to avoid leaving stale intents. AGFL free accounting differs from regular free accounting. Realtime support is conditional, so non-RT builds must reject recovered RT EFI/EFD records as corruption.

## Test and Build Signals
Tests should cover deferred free transaction roll, log recovery of EFI without EFD, EFD cancellation, AGFL single-block free, realtime free with and without `CONFIG_XFS_RT`, zoned realtime free, and corrupted log item lengths. The visible source contains a duplicated assignment in EFI 64-bit copy, but it is harmless; build coverage should still compile all RT and non-RT branches.
