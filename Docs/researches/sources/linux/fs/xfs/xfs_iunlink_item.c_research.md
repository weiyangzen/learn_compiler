# Research: sources/linux/fs/xfs/xfs_iunlink_item.c

## Purpose
This file implements the in-memory log item used to update an inode cluster buffer's on-disk `di_next_unlinked` pointer during transaction precommit. It preserves correct logging order for unlinked-list updates.

## Important APIs and Data Structures
The exported cache pointer is `xfs_iunlink_cache`, and the public function is `xfs_iunlink_log_inode`. Internal helpers include `xfs_iunlink_item_release`, `xfs_iunlink_item_sort`, `xfs_iunlink_log_dinode`, and `xfs_iunlink_item_precommit`. The main data structure is `struct xfs_iunlink_item`, which embeds `struct xfs_log_item` and stores the inode, perag reference, old next-agino value, and new next-agino value.

## Control Flow
Callers invoke `xfs_iunlink_log_inode` with a transaction, inode, perag, and replacement unlinked-list pointer. The function validates agino values, rejects non-null self-links, allocates a log item, records the old and new pointer, holds the perag, joins the item to the transaction, and marks it dirty. At transaction precommit, `xfs_iunlink_item_precommit` maps the inode cluster buffer, verifies that the on-disk pointer still matches the expected old value, writes the new value, recalculates the dinode CRC, logs the exact buffer range, removes the item from the transaction, and releases it.

## Dependencies
The file depends on XFS transaction log items, inode buffer mapping, dinode CRC calculation, per-AG references, inode verifier error reporting, tracepoints, and transaction buffer logging APIs.

## Integration Points
Unlink and inode garbage-collection paths use this item to order updates to the unlinked inode list. The log item operations table integrates with the transaction precommit machinery through `iop_precommit`, `iop_sort`, and `iop_release`.

## Risks
The old pointer verification is critical: writing over an unexpected `di_next_unlinked` value would corrupt the AG unlinked list. Stale inode cluster buffers must not be relogged because that could clear stale state during inode cluster freeing. Perag references and kmem cache objects must be released exactly once through the log item lifecycle.

## Test and Build Signals
Build signals include log item, transaction, inode buffer, and perag dependencies compiling together. Runtime signals include unlink-heavy workloads, inodegc, crash recovery of unlinked inode lists, detection of mismatched old pointers as corruption, and absence of stale-buffer relogging.
