# Research: sources/linux/fs/btrfs/qgroup.c

## Purpose
This file implements Btrfs quota groups. It manages quota configuration trees, in-memory qgroup topology, full accounting through delayed-reference/backref walks, simple quota accounting, qgroup limits, data and metadata reservations, rescan workers, snapshot/subvolume inheritance, dropped-subvolume cleanup, and relocation subtree-swap tracking.

## Important APIs/Data Structures
- Mode helpers: `btrfs_qgroup_mode()`, `btrfs_qgroup_enabled()`, and `btrfs_qgroup_full_accounting()`.
- Configuration lifecycle: `btrfs_read_qgroup_config()`, `btrfs_free_qgroup_config()`, `btrfs_quota_enable()`, and `btrfs_quota_disable()`.
- Topology and limits: `btrfs_add_qgroup_relation()`, `btrfs_del_qgroup_relation()`, `btrfs_create_qgroup()`, `btrfs_remove_qgroup()`, `btrfs_limit_qgroup()`, and `btrfs_qgroup_cleanup_dropped_subvolume()`.
- Full accounting trace/account APIs: `btrfs_qgroup_trace_extent()`, `btrfs_qgroup_trace_extent_nolock()`, `btrfs_qgroup_trace_extent_post()`, `btrfs_qgroup_trace_leaf_items()`, `btrfs_qgroup_trace_subtree()`, `btrfs_qgroup_account_extent()`, `btrfs_qgroup_account_extents()`, and `btrfs_run_qgroups()`.
- Snapshot/inherit APIs: `btrfs_qgroup_check_inherit()` and `btrfs_qgroup_inherit()`.
- Reservation APIs: `btrfs_qgroup_reserve_data()`, `btrfs_qgroup_free_data()`, `btrfs_qgroup_release_data()`, `btrfs_qgroup_reserve_meta_prealloc()`, `btrfs_qgroup_free_meta_prealloc()`, `btrfs_qgroup_free_meta_all_pertrans()`, `btrfs_qgroup_convert_reserved_meta()`, and `btrfs_qgroup_free_refroot()`.
- Rescan APIs: `btrfs_qgroup_rescan()`, `btrfs_qgroup_rescan_resume()`, and `btrfs_qgroup_wait_for_completion()`.
- Relocation support: `btrfs_qgroup_init_swapped_blocks()`, `btrfs_qgroup_add_swapped_blocks()`, `btrfs_qgroup_trace_subtree_after_cow()`, and `btrfs_qgroup_clean_swapped_blocks()`.
- Simple quota update: `btrfs_record_squota_delta()`.
- Internal state is organized around `fs_info->qgroup_tree`, `fs_info->dirty_qgroups`, `struct btrfs_qgroup`, `struct btrfs_qgroup_list`, xarray dirty extent records, qgroup reservation counters, and swapped-block rbtrees.

## Control Flow
Mount-time configuration reads the quota tree in two passes. The first pass reads status, info, and limit items into qgroups, marks inconsistency on invalid combinations, and creates sysfs entries. The second pass reads relation items and links member/parent qgroups. If persisted flags say quotas are on, the filesystem quota-enabled bit is set; if rescan was pending, rescan initialization resumes from the saved progress.

Quota enable creates the quota tree and status item, creates qgroup info/limit items for existing roots plus the default filesystem tree objectid, updates in-memory rbtrees and sysfs, commits the transaction, then sets quota enabled. Full qgroups start as inconsistent and queue a rescan; simple qgroups set simple-mode state and skip rescan. Quota disable clears the enabled bit, waits for rescan completion, flushes outstanding reservations, removes in-memory config, cleans and deletes the quota tree, and commits.

Relation, creation, removal, and limit operations serialize with `qgroup_ioctl_lock`, update on-disk quota-tree items, then update in-memory topology under `qgroup_lock`. Fast relation accounting is possible when the child qgroup has only exclusive references; otherwise the full mode is marked inconsistent. Simple qgroup deletion uses stricter usage/member rules because simple quotas do not become inconsistent.

Full accounting records dirty extents into the transaction delayed-ref xarray. The post step records old roots by walking commit roots. At transaction commit, `btrfs_qgroup_account_extents()` finds new roots, optionally filters skipped roots, and calls `btrfs_qgroup_account_extent()`. Counter updates propagate through parent qgroups, compare old/new refcounts, and update referenced/exclusive counters. `btrfs_run_qgroups()` writes dirty qgroup info/limit items and status back to disk.

Rescan initializes progress, clears runtime no-accounting flags, zeroes qgroup counters, then a worker scans extent items from commit roots. Each extent is resolved to roots and accounted as newly referenced. Completion clears or sets inconsistency and updates the status item.

Data reservations set `EXTENT_QGROUP_RESERVED` in the inode io tree and reserve only newly marked bytes against the root qgroup and all parents. Freeing or releasing clears io-tree bits; freeing also releases qgroup reservation counters. Metadata reservations track preallocated and per-transaction counters at both qgroup and root level, can flush delalloc/ordered extents/transactions on `-EDQUOT`, and convert prealloc reservations to per-transaction reservations when a transaction consumes them.

Relocation subtree-swap support records swapped subtrees during balance, delays expensive scans, and later traces both relocated and subvolume subtrees if a swapped subtree is COWed. At transaction commit the unused swapped-block records are cleaned.

Simple quota accounting bypasses full backref tracking. `btrfs_record_squota_delta()` applies generation-filtered increments or decrements directly to the root qgroup and all parents, updating referenced and exclusive counters together.

## Dependencies
This file depends on scheduler, page cache/writeback, block device, rb-tree, slab, workqueue, Btrfs UAPI quota structures, transactions, disk I/O, locking, ulists, backref walking, extent I/O trees, block groups, sysfs, tree modification logging, filesystem state, accessors, extent-tree/root-tree helpers, and tree-checker parent validation.

## Integration Points
- Mount and unmount paths call config read/free and quota leak checks.
- Ioctl paths call enable/disable, relation, create/remove, limit, rescan, and inherit validation helpers.
- Transaction commit calls dirty extent accounting and writes qgroup status/info/limit items.
- Delayed-ref and extent-tree paths trace extents before ownership/refcount changes.
- File write paths reserve, release, and free data quota through inode io-tree bits.
- Metadata reservation paths reserve and convert qgroup metadata bytes during transaction setup and commit.
- Snapshot/subvolume creation calls qgroup inheritance to create the destination qgroup and parent relations.
- Subvolume deletion and relocation use subtree tracing and swapped-block tracking to keep full accounting correct or intentionally mark it inconsistent when the work is too large.
- Sysfs entries mirror qgroup lifecycle and are added/removed with qgroup creation/destruction.

## Risks
- Lock ordering is delicate: `qgroup_ioctl_lock`, `qgroup_lock`, transaction handles, rescan locks, commit roots, and extent-buffer locks have explicit ordering constraints to avoid deadlocks.
- Full accounting correctness depends on old/new root backref walks using the right root view at the right transaction phase.
- Large subtree drops may intentionally mark qgroups inconsistent instead of doing prohibitive work.
- Reservation underflow is guarded with warnings and clamping, but can still signal mismatched reserve/free lifetimes.
- Quota disable must flush delalloc, ordered extents, delayed iputs, and transactions or later completions can free reservations from a disabled/re-enabled generation.
- Simple quotas are generation-based and intentionally skip extents predating enablement; callers must provide correct generation and root ids.
- Xarray indices for dirty extents have a 32-bit page-cache limit guard on 32-bit systems.
- Relocation swapped-block records must match bytenr/generation/first key; mismatches mark qgroups inconsistent.
- Updating status/info items during errors can itself fail, so inconsistency flags are used as a recoverable signal.

## Test/Build Signals
- Build signals include prototype consistency with `qgroup.h`, tracepoint argument compatibility, and successful references to all quota tree item accessors.
- Unit/sanity coverage is exposed through `btrfs_verify_qgroup_counts()` under `CONFIG_BTRFS_FS_RUN_SANITY_TESTS`.
- Functional tests should cover full quota enable/disable, simple quota enable/disable, relation add/delete, qgroup creation/removal, limit enforcement with `-EDQUOT`, reservation retry after flushing, snapshot inheritance, dropped-subvolume cleanup, rescan pause/resume/completion, and relocation subtree swaps.
- Runtime signals include qgroup sysfs entries, dirty qgroup item updates at commit, rescan progress/status flags, warnings for inconsistent config, quota leak warnings at close, and tracepoints for reserve/release/accounting operations.
- Failure-path signals include `-ENOTCONN` when quotas are absent, `-EINVAL` for invalid inheritance or relation levels, `-EBUSY` for non-removable qgroups, `-ENOMEM` for allocation failures, `-EOVERFLOW` on invalid 32-bit dirty extent indices, and inconsistency marking for failed accounting/update paths.
