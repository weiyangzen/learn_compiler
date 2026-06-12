# Research: sources/linux/fs/xfs/xfs_iunlink_item.h

## Purpose
This header declares the in-memory XFS iunlink log item used to record deferred `di_next_unlinked` inode pointer updates.

## Important APIs and Data Structures
It defines `struct xfs_iunlink_item`, containing an embedded `struct xfs_log_item`, target `struct xfs_inode *`, held `struct xfs_perag *`, and old/new `xfs_agino_t` list pointers. It declares the slab cache pointer `xfs_iunlink_cache` and the API `xfs_iunlink_log_inode`.

## Control Flow
The header has no executable control flow. It provides the object layout and function declaration used by unlink-list update callers and implemented in `xfs_iunlink_item.c`.

## Dependencies
The structure depends on XFS log item definitions, inode and perag types, transaction types, and allocation group inode number types. The header forward declares transaction, inode, and perag structures for consumers.

## Integration Points
Transaction code and unlink-list maintenance code use `xfs_iunlink_log_inode` to attach an iunlink item to a transaction. The implementation consumes `xfs_iunlink_cache` for object allocation and release.

## Risks
The structure is tied to transaction precommit behavior; changing fields or ownership rules without matching implementation updates risks list corruption or reference leaks. The public cache pointer must be initialized by broader XFS slab setup code before use.

## Test and Build Signals
Build signals include successful compilation of unlink-list maintenance and transaction code using this header. Runtime signals are indirect through unlink, inodegc, and crash-recovery tests that exercise unlinked inode chain updates.
