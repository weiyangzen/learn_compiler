# Research: sources/linux/fs/xfs/xfs_refcount_item.h

## Purpose
`xfs_refcount_item.h` defines the in-core log item structures and public helpers for deferred refcount btree updates. These items make refcount operations recoverable across transaction rolls and crashes.

## Important APIs/Data Structures
- `XFS_CUI_MAX_FAST_EXTENTS` sets the slab-backed fast allocation threshold for refcount update intent items.
- `struct xfs_cui_log_item` represents a refcount update intent, with a log item header, reference count, next-extent index, and embedded `xfs_cui_log_format`.
- `xfs_cui_log_item_sizeof` computes the variable-sized CUI allocation size for a given extent count.
- `struct xfs_cud_log_item` represents the done item that points back to the CUI and logs the completed intent id.
- `xfs_cui_cache` and `xfs_cud_cache` are the slab caches used by the implementation.
- Public helpers include `xfs_refcount_defer_add`, `xfs_cui_log_space`, and `xfs_cud_log_space`.

## Control Flow
The header documents the intended flow: a CUI is logged in the first transaction of a rolled series, refcount btree updates are performed later, and a CUD is logged in the transaction that completes the updates. During recovery, any committed CUI without a matching CUD is replayed.

## Dependencies
This header depends on log format structures such as `xfs_cui_log_format` and `xfs_cud_log_format`, plus `struct xfs_log_item`, `xfs_trans`, `xfs_mount`, and kernel slab cache infrastructure supplied by included users.

## Integration Points
`xfs_refcount_item.c` implements allocation, formatting, deferred-op callbacks, recovery operations, and log item ops. Reflink and CoW code schedule refcount changes through refcount helpers that ultimately use `xfs_refcount_defer_add`.

## Risks
The CUI/CUD pairing is a crash-consistency contract. Incorrect extent counts, flags, or done-item linkage can cause recovery to replay wrong updates or leak intents. The variable-sized structure calculation must stay aligned with the on-disk log format helpers.

## Test/Build Signals
Signals include successful build of refcount intent log item code, log recovery tests with incomplete refcount updates, transaction roll tests for reflink/CoW, and slab allocation/free coverage for both fast and large CUI extents.
