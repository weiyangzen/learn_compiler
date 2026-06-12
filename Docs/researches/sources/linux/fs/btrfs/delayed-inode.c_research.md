# Research: sources/linux/fs/btrfs/delayed-inode.c

## Purpose
This file implements delayed inode and delayed directory-index processing for Btrfs. It batches inode item updates, directory index insertions, directory index deletions, and selected inode ref deletions so high-frequency namespace operations can defer btree modifications and flush them in batches or during transaction commit.

## Important APIs and Data Structures
Initialization is handled by `btrfs_delayed_inode_init()`, `btrfs_delayed_inode_exit()`, and `btrfs_init_delayed_root()`. The main structures are `struct btrfs_delayed_node`, which is keyed by inode id and tracks per-inode delayed state, and `struct btrfs_delayed_item`, which stores delayed directory index insertions or deletions in rbtrees. Public operations include `btrfs_insert_delayed_dir_index()`, `btrfs_delete_delayed_dir_index()`, `btrfs_run_delayed_items()`, `btrfs_commit_inode_delayed_items()`, `btrfs_commit_inode_delayed_inode()`, `btrfs_delayed_update_inode()`, `btrfs_fill_inode()`, readdir helpers, log helpers, and cleanup helpers.

## Control Flow
Delayed nodes are looked up through the inode cache or `root->delayed_nodes` xarray, created from a slab cache, then queued on the filesystem delayed root when their item count becomes nonzero. Directory index insertion builds a serialized `struct btrfs_dir_item`, inserts it into the insertion rbtree, reserves delayed metadata by leaf batch, and later flushes batches with `btrfs_insert_empty_items()`. Directory index deletion first cancels a pending insertion if possible; otherwise it creates a deletion item and later deletes matching btree items in batches. Inode updates snapshot VFS/Btrfs inode fields into `node->inode_item`, then `__btrfs_update_delayed_inode()` writes the on-disk item and optionally deletes an inode ref. Background workers run prepared nodes when the item count crosses thresholds, while transaction commit drains delayed items synchronously.

## Dependencies
The implementation depends on xarrays, rbtrees, refcounting, mutexes, spinlocks, Btrfs transaction machinery, delayed block reservations, qgroup metadata reservation, inode item accessors, directory item layout, btree insertion/deletion helpers, workqueues, and optional debug ref tracking.

## Integration Points
Directory mutation code uses the delayed dir-index APIs to defer secondary index updates. Inode dirtying paths use `btrfs_delayed_update_inode()`, eviction uses `btrfs_remove_delayed_node()` and kill helpers, transaction commit calls `btrfs_run_delayed_items()`, readdir merges delayed items with committed directory entries, and tree logging temporarily collects delayed items so logs include pending directory changes.

## Risks
The delayed node reference model is subtle because references can come from the inode cache, xarray, global node list, prepared list, readdir lists, and log lists. Metadata reservation is intentionally batched by expected leaf usage, so insert/delete cancellation must release the correct delayed block reserve amount. Async workers ignore some transient errors and rely on commit-time retry, making transaction abort handling important. Lock ordering between delayed node mutexes and btree paths is explicitly managed to avoid deadlocks.

## Test and Build Signals
Build coverage requires delayed inode slab setup and all Btrfs transaction, qgroup, and directory item helpers. Runtime signals include successful create/unlink/rename workloads under fsstress, no delayed-root leaks at unmount, correct readdir visibility for pending entries, correct log replay behavior, balanced delayed block reservations, and no ref-tracker leaks when `CONFIG_BTRFS_DEBUG` and `REF_TRACKER` are enabled.
