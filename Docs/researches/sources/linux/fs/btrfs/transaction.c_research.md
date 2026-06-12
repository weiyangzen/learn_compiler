# Research: sources/linux/fs/btrfs/transaction.c

## Purpose

This file implements the Btrfs transaction engine. It owns transaction creation and joining, metadata reservation, root recording, transaction end, commit sequencing, snapshot creation during commit, writeout/wait of dirty tree blocks, abort cleanup, deleted snapshot cleanup, and the slab cache for transaction handles.

## Important APIs/Data Structures

- Public transaction entry points include `btrfs_start_transaction()`, `btrfs_start_transaction_fallback_global_rsv()`, `btrfs_join_transaction()`, `btrfs_join_transaction_spacecache()`, `btrfs_join_transaction_nostart()`, `btrfs_attach_transaction()`, and `btrfs_attach_transaction_barrier()`.
- Public completion/commit APIs include `btrfs_end_transaction()`, `btrfs_end_transaction_throttle()`, `btrfs_commit_transaction()`, `btrfs_commit_transaction_async()`, `btrfs_commit_current_transaction()`, and `btrfs_wait_for_commit()`.
- Commit support APIs include `btrfs_write_marked_extents()`, `btrfs_wait_tree_log_extents()`, `btrfs_transaction_blocked()`, `btrfs_should_end_transaction()`, and `btrfs_throttle()`.
- Root and cleanup APIs include `btrfs_record_root_in_trans()`, `btrfs_add_dropped_root()`, `btrfs_add_dead_root()`, `btrfs_maybe_wake_unfinished_drop()`, and `btrfs_clean_one_deleted_snapshot()`.
- Important structures are `struct btrfs_transaction`, `struct btrfs_trans_handle`, `struct btrfs_pending_snapshot`, `struct btrfs_root`, `struct btrfs_fs_info`, extent I/O trees, delayed-ref roots, block reservations, and per-transaction lists.

## Control Flow

- `join_transaction()` either attaches to `fs_info->running_transaction` or allocates and initializes a new `struct btrfs_transaction`, sets state to `TRANS_STATE_RUNNING`, initializes delayed refs, dirty/pinned extent trees, wait queues, lists, and advances the filesystem generation.
- `start_transaction()` performs qgroup and metadata reservations before joining, handles freeze write protection, waits for blocked commits when needed, allocates a `struct btrfs_trans_handle`, associates it with `current->journal_info`, optionally allocates chunks, records the root in the transaction, and converts qgroup reservations from prealloc to per-transaction.
- `__btrfs_end_transaction()` releases metadata reservations, creates pending block groups, releases chunk metadata, drops freeze protection, uninhibits extent-buffer writeback, decrements writer counters, wakes commit waiters, propagates abort/readonly errors, and frees the handle.
- `btrfs_commit_transaction()` is the main state machine: it flushes delayed refs/items and dirty block groups, transitions through `COMMIT_PREP`, `COMMIT_START`, `COMMIT_DOING`, `UNBLOCKED`, `SUPER_COMMITTED`, and `COMPLETED`, waits for external writers and ordered extents, pauses scrub, creates pending snapshots, commits fs roots and cow-only roots, performs qgroup accounting, switches commit roots, writes dirty tree blocks, writes superblocks, finishes extent commit, updates last committed transid, and frees transaction references.
- Snapshot creation is deferred to commit time through `pending_snapshots`; `create_pending_snapshot()` allocates a root id, sets qgroup skip state, handles relocation hooks, copies the source root, inserts root refs and directory items, updates UUID trees, and performs qgroup inheritance/accounting.
- Abort paths call `cleanup_transaction()`, release reservations, clean pending block groups, abort the transaction, remove it from `trans_list`, clean delayed state, cancel scrub when safe, and free the handle.

## Dependencies

- The file includes broad Btrfs internals: ctree, disk I/O, extent I/O, locking, tree log, volumes, device replace, qgroup, block group, space info, fs, accessors, extent tree, root tree, directory items, UUID tree, ioctl, relocation, scrub, ordered data, and delayed inode.
- It depends on kernel filesystem, writeback, scheduler, block device, slab, UUID, timekeeping, and page-cache APIs.
- It uses lockdep instrumentation, wait queues, atomics/refcounts, spinlocks, mutexes/rwsems, radix trees, xarrays, extent I/O trees, and block reservations.
- Commit writeout depends on helpers such as `btrfs_run_delayed_refs()`, `btrfs_run_delayed_items()`, `btrfs_start_dirty_block_groups()`, `btrfs_write_dirty_block_groups()`, `btrfs_write_and_wait_transaction()`, `write_all_supers()`, and `btrfs_finish_extent_commit()`.

## Integration Points

- This is the central coordination point for all Btrfs metadata mutations: callers acquire transaction handles before changing trees and release or commit through this file's APIs.
- Space reservation integrates with qgroups, delayed refs, chunk allocation, relocation roots, transaction block reserves, delayed-ref reserves, and the global reserve fallback path.
- The transaction state machine gates new writers and joiners through `btrfs_blocked_trans_types[]`, `transaction_wait`, `transaction_blocked_wait`, and writer counters.
- Root updates integrate with fs root radix tags, relocation roots, log tree cleanup, dirty cow-only roots, commit-root switching, and superblock root pointers.
- Snapshot, qgroup, relocation, scrub, tree log, device replacement/statistics, dirty block groups, and UUID tree handling all converge in the commit critical section.

## Risks

- Transaction state ordering is high-risk: incorrect transitions or wakeups can deadlock writers, allow modifications during commit, or expose a superblock that points at unwritten metadata.
- Reservation unwinds are complex because qgroup prealloc, transaction reserve, delayed-ref reserve, chunk reserve, and freeze write protection are acquired in different phases.
- Snapshot creation during commit mixes directory updates, qgroup inheritance, relocation hooks, UUID tree updates, root copying, and forced COW; partial errors must distinguish transaction-fatal errors from snapshot-local errors.
- Abort cleanup must avoid use-after-free while other tasks or the transaction kthread may still hold references.
- The code contains special handling for fsync, freeze, scrub, relocation, zoned delayed-ref refill, and log tree locking, making concurrency regressions easy if commit ordering changes.

## Test/Build Signals

- Build signal: `btrfs_transaction_init()` must create the `btrfs_trans_handle` slab cache, and `btrfs_transaction_exit()` must destroy it cleanly.
- Runtime success signals include transactions reaching `TRANS_STATE_COMPLETED`, `btrfs_set_last_trans_committed()` advancing, commit waiters waking, and `trace_btrfs_transaction_commit()` firing.
- Error signals include transaction abort warnings, `BTRFS_FS_STATE_TRANS_ABORTED`, `BTRFS_FS_ERROR`, returned abort errnos from end/commit/wait APIs, and logged writeout/superblock failures.
- Functional coverage should include normal start/end, concurrent commit waiters, async commit, fsync waiting for `SUPER_COMMITTED`, snapshot creation, qgroup modes, aborted commits, deleted snapshot cleanup, and freeze/scrub interactions.
