# Research: sources/linux/fs/btrfs/qgroup.h

## Purpose
This header defines the public quota-group model and API for Btrfs. It documents the three major qgroup activities: reserving space, tracing changed extents, and accounting those extents into referenced/exclusive counters.

## Important APIs/Data Structures
- Runtime-only status flags `BTRFS_QGROUP_RUNTIME_FLAG_CANCEL_RESCAN` and `BTRFS_QGROUP_RUNTIME_FLAG_NO_ACCOUNTING` share the status flags word without being persisted.
- `BTRFS_QGROUP_DROP_SUBTREE_THRES_DEFAULT` defines the default subtree level threshold after which drops are treated as too expensive for exact tracing.
- `struct btrfs_qgroup_extent_record` records a dirty extent's length, optional data reservation to free at commit, reference root, and old roots.
- `struct btrfs_qgroup_swapped_block` records delayed qgroup tracing data for relocation subtree swaps: levels, bytenrs, generations, snapshot generation, first key, and whether leaves need tracing.
- `enum btrfs_qgroup_rsv_type` separates data, per-transaction metadata, and preallocated metadata reservations.
- `struct btrfs_qgroup_rsv` stores reservation bytes by reservation type.
- `struct btrfs_qgroup` is the in-memory qgroup node with referenced/exclusive counters, limits, reservations, parent/member lists, dirty/iterator lists, rb-tree node, temporary accounting refcounts, and sysfs kobject.
- `struct btrfs_qgroup_list` links member and parent qgroups.
- `struct btrfs_squota_delta` describes a simple-quota usage delta.
- `enum btrfs_qgroup_mode` distinguishes disabled, full, and simple qgroup modes.
- The declared APIs cover mode checks, enable/disable/rescan, relation management, qgroup lifecycle, limits, config read/free, tracing/accounting, inheritance, data and metadata reservations, swapped-block handling, quota leak checking, and simple-quota delta recording.

## Control Flow
Callers first check qgroup mode with `btrfs_qgroup_mode()` or convenience helpers. Management paths use the enable/disable/config/relation/create/remove/limit APIs under the locking rules enforced by the implementation. Write and metadata paths reserve quota before modifying data or metadata, then release or free reservations as I/O and transactions progress.

Full accounting paths trace dirty extents into `btrfs_qgroup_extent_record` objects, account them at transaction commit, and write dirty qgroups. Rescan paths initialize and wait for asynchronous full-tree accounting. Snapshot paths validate user-provided inheritance, create the new qgroup, and link it to requested parents. Relocation paths use swapped-block helpers to delay subtree tracing until COW makes it necessary.

Simple quota paths submit `struct btrfs_squota_delta` updates instead of full backref tracing.

## Dependencies
The header includes Linux type, spinlock, rbtree, kobject, list, and Btrfs UAPI tree definitions. It forward-declares Btrfs filesystem, root, transaction, delayed-ref, inode, block-group, and swapped-block related types needed by the API.

## Integration Points
- `qgroup.c` implements the declarations and owns the in-memory trees/lists.
- Ioctl, mount, transaction, delayed-ref, writeback, metadata reservation, snapshot, subvolume deletion, relocation, and sysfs code depend on these declarations.
- Tracepoints use the qgroup reservation operation enum values.
- Sanity tests can call `btrfs_verify_qgroup_counts()` when enabled.

## Risks
- `struct btrfs_qgroup` exposes many fields used by implementation and sysfs; callers must respect locking even though the structure is visible.
- Reservation type semantics differ: data follows inode io-tree bits, metadata prealloc can be converted, and per-transaction metadata is freed at commit.
- Runtime flags intentionally live in the same field as persisted flags, so new persisted flag values must avoid collision.
- `btrfs_qgroup_extent_record` indexes are derived externally from bytenr shifted by sectorsize bits; mismatched sizes break dirty extent accounting.
- Iterator list heads inside `struct btrfs_qgroup` require cleanup after use to avoid corrupting later traversals.

## Test/Build Signals
- Compile-time coverage checks that all users agree on qgroup structure fields, enum values, and function prototypes.
- Runtime coverage should include full and simple modes, all reservation types, relation graph traversal, rescan state, inheritance, swapped-block tracing, and dropped-subvolume cleanup.
- Sanity tests can verify expected referenced/exclusive counters through the conditional test helper.
- Leak detection is exposed through `btrfs_check_quota_leak()` and reserved-space warnings.
