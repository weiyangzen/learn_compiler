# Research: sources/linux/fs/btrfs/tree-log.c

## Purpose
`tree-log.c` implements the Btrfs tree log, a write-ahead log used by fsync/O_SYNC paths to persist selected inode, directory, extent, xattr, and name changes without forcing a full transaction commit. It also owns mount-time log replay, where logged items are copied back into subvolume trees, referenced extents and checksums are repaired, directory deletions are replayed, link counts are fixed, and the log trees are freed or invalidated.

## Important APIs/Data Structures
- Public entry points defined here include `btrfs_log_dentry_safe()`, `btrfs_sync_log()`, `btrfs_recover_log_trees()`, `btrfs_free_log()`, `btrfs_free_log_root_tree()`, `btrfs_del_dir_entries_in_log()`, `btrfs_del_inode_ref_in_log()`, `btrfs_pin_log_trans()`, `btrfs_end_log_trans()`, `btrfs_record_unlink_dir()`, `btrfs_record_snapshot_destroy()`, `btrfs_record_new_subvolume()`, and `btrfs_log_new_name()`.
- `struct walk_control` carries replay/free traversal state: replay stage, log root, target subvolume root, transaction handle, current log leaf/key/slot, subvolume scratch path, and whether the traversal is pinning or freeing log extents.
- Replay stages are `LOG_WALK_PIN_ONLY`, `LOG_WALK_REPLAY_INODES`, `LOG_WALK_REPLAY_DIR_INDEX`, and `LOG_WALK_REPLAY_ALL`; they deliberately split block pinning, inode creation, directory index replay, and final item replay.
- Logging modes for `btrfs_log_inode()` are `LOG_INODE_ALL` and `LOG_INODE_EXISTS`, separating a full inode fsync from minimal ancestor/name existence logging.
- Per-root log coordination uses `root->log_mutex`, `root->log_writers`, `root->log_commit[]`, `root->log_ctxs[]`, `root->log_transid`, `root->log_transid_committed`, `root->log_start_pid`, and `BTRFS_ROOT_HAS_LOG_TREE` / `BTRFS_ROOT_MULTI_LOG_TASKS`.
- `struct btrfs_log_ctx` is consumed throughout for the inode being logged, log transaction id/result, ordered extents, conflict inode tracking, new-dentry state, and a reusable scratch extent buffer for safe leaf cloning.
- Log tree items include ordinary inode, xattr, inode ref/extref, extent data, and directory index items, plus `BTRFS_DIR_LOG_INDEX_KEY` range markers that make replay delete directory entries missing from the log within authoritative ranges.

## Control Flow
Normal fsync starts at `btrfs_log_dentry_safe()`, which gets the parent dentry and calls `btrfs_log_inode_parent()` for full inode logging. `btrfs_log_inode_parent()` rejects cases that require full commits, joins or creates a per-root log transaction with `start_log_trans()`, logs the target inode, logs required parents/ancestors/new dentries, converts hard errors to `BTRFS_LOG_FORCE_COMMIT`, removes failed contexts, and ends the log writer section.

`btrfs_log_inode()` is the main producer. It locks `inode->log_mutex`, detects whether the inode was already logged in this transaction, chooses fast or full logging based on inode type and runtime flags, drops or truncates stale log items when needed, copies inode/xattr/extent items into the log, logs holes and prealloc extents, logs changed extent maps and checksums, logs directory changes and delayed items for full directory fsyncs, records `logged_trans` / `last_log_commit`, and finally logs any conflicting inodes needed to keep replay unambiguous.

Directory logging scans `BTRFS_DIR_INDEX_KEY` items changed in the current transaction, batches copies to the log, and inserts `BTRFS_DIR_LOG_INDEX_KEY` ranges for gaps/deletions. Rename, link, unlink, snapshot destroy, and subvolume create paths feed the log indirectly through helpers that either delete stale logged names/refs, record deletion ranges, mark inodes for full copy, or set `last_unlink_trans` so a later fsync falls back to a full transaction commit when replay would otherwise be unsafe.

`btrfs_sync_log()` commits a log transaction. It serializes commit slots, waits for log writers, writes marked pages for the per-subvolume log root, snapshots the log root item, updates the global log-root tree, writes and waits for both log trees, records the log root pointer/level in the superblock under `tree_log_mutex`, advances committed log transaction ids, propagates return values to all waiting `btrfs_log_ctx` entries, and wakes log waiters. Zoned filesystems add sequential-write constraints that can force commits or wait for the previous log commit.

Mount-time replay starts at `btrfs_recover_log_trees()`. It starts a transaction, first walks the log-root tree to pin log metadata/data extents, then repeatedly scans every logged subvolume root through the inode, directory-index, and full replay stages. `replay_one_buffer()` reads log leaves and dispatches item types: inode items call `overwrite_item()`, directory index items call `replay_one_dir_item()`, xattrs are overwritten, inode refs/extrefs are reconciled, and extent data calls `replay_one_extent()`. After the final stage, link counts and free object ids are fixed, then the replay transaction is committed.

Log cleanup uses `walk_log_tree()` with `process_one_buffer()` / `clean_log_buffer()` to traverse, pin, write, clean, or free log tree blocks. `btrfs_free_log()` and `btrfs_free_log_root_tree()` release per-root and global log trees at full transaction commit or cleanup time.

## Dependencies
The file depends on core Btrfs transaction, root, btree, extent, inode, directory item, checksum, delayed inode, qgroup, orphan, compression, block-group, space-info, locking, disk I/O, and tree-checker helpers exposed by the included Btrfs headers. Linux kernel helpers provide scheduling, slab allocation, block plugs, list sorting, inode versioning, wait queues, atomics, mutexes, spinlocks, and NOFS allocation context.

Persistent data dependencies are the Btrfs item formats and keys accessed through accessors: inode items, file extent items, directory items, inode refs/extrefs, root items, checksum items, extent items, and superblock log-root fields. Runtime dependencies include ordered extents, extent maps, delayed items, dentry parents, fscrypt disk names, and root/inode runtime flags.

## Integration Points
`btrfs_log_dentry_safe()` is the fsync-facing entry point for a dentry. `btrfs_sync_log()` is the durability boundary that writes log trees and updates superblocks. `btrfs_recover_log_trees()` is the mount recovery hook for replaying a persisted log-root tree.

The rename/link/unlink integration points are `btrfs_del_dir_entries_in_log()`, `btrfs_del_inode_ref_in_log()`, `btrfs_record_unlink_dir()`, and `btrfs_log_new_name()`. They keep already-synced logs coherent when names move or disappear and force full commits when the log cannot represent the operation safely.

The snapshot/subvolume integration points are `btrfs_record_snapshot_destroy()` and `btrfs_record_new_subvolume()`, which prevent directory logging from replaying references to roots whose create/delete state is not safely represented by the tree log. The transaction-commit side calls `btrfs_free_log()` / `btrfs_free_log_root_tree()` to remove log trees after a full commit makes them obsolete.

## Risks
- Incorrect log/full-commit decisions can lose renames, resurrect deleted names, duplicate links, or leave stale directory entries after replay.
- Replay ordering is fragile: inodes must exist before refs, directory index items need their own pass, and extents/checksums must be replayed with correct reference and overlap handling.
- Concurrency hazards are significant around `log_mutex`, `log_writers`, commit slots, inode `log_mutex`, `logged_trans`, delayed items, and rename/link updates to already committed log state.
- Extent replay must account for holes, prealloc extents past EOF, inline extents, compressed extents, reflinked extents, qgroup tracing, checksum overlap deletion, and NO_HOLES behavior.
- Memory allocation while holding transaction/log context can deadlock unless NOFS and scratch extent-buffer cloning patterns are respected.
- Zoned filesystems impose sequential write constraints that change start/sync behavior and can require full commits.
- Error handling intentionally marks the log for a full commit or aborts the transaction; missed propagation could allow an inconsistent log to be committed.

## Test/Build Signals
Build signals include successful compilation of this file with the Btrfs object set, no unresolved references to the many internal Btrfs helpers, and warning-clean handling of assertions, fallthrough-style control flow, and static functions.

Runtime/test signals should cover fsync of regular files, directories, symlinks, xattrs, hard links, renames across directories, unlinks after prior fsync, O_TMPFILE/no-link cases, snapshot deletion, subvolume creation, reflinked extents, compressed extents, prealloc extents past EOF, hole punching with NO_HOLES, delayed directory items, ENOSPC/error fallback to full commit, log replay after power-failure simulation, qgroup/csum correctness, and zoned filesystem log sync behavior.
