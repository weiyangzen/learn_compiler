# Research: sources/linux/fs/btrfs/tree-log.h

## Purpose
`tree-log.h` declares the public interface and shared context for Btrfs tree logging. It exposes the fsync log producer, log sync, log replay, log cleanup, rename/unlink/subvolume bookkeeping, and small helpers for forcing or detecting a full transaction commit fallback.

## Important APIs/Data Structures
- `BTRFS_NO_LOG_SYNC` is a special positive result from `btrfs_log_dentry_safe()` meaning the inode/dentry did not need a log sync.
- `BTRFS_LOG_FORCE_COMMIT` is a negative sentinel outside normal errno space that tells callers the tree log is unsafe or unavailable and a full transaction commit is required.
- `struct btrfs_log_ctx` carries per-log-operation state: `log_ret`, `log_transid`, flags for new dentries/new names/delayed dentries/conflict logging, whether the inode was logged before, the target `btrfs_inode`, the root log-context list node, ordered extents for fast fsync, conflicting inodes, and an optional reusable scratch extent buffer.
- `btrfs_set_log_full_commit()` records the current transaction id in `fs_info->last_trans_log_full_commit`.
- `btrfs_need_log_full_commit()` checks whether the current transaction has already been marked as requiring a full commit.
- Declared functions cover context initialization/release, log sync/free/replay, safe dentry logging, deletion of logged directory entries and inode refs, log transaction pin/end, unlink/snapshot/subvolume bookkeeping, and logging a new name after link or rename.

## Control Flow
Callers initialize `struct btrfs_log_ctx` with `btrfs_init_log_ctx()` before asking `btrfs_log_dentry_safe()` to log a dentry. Logging may populate ordered extents, conflict inode state, scratch buffers, and a log transaction id. If logging succeeds and needs persistence, callers synchronize the log with `btrfs_sync_log()`. If any logging path returns `BTRFS_LOG_FORCE_COMMIT` or `btrfs_need_log_full_commit()` becomes true, callers must use a full transaction commit instead.

During rename, link, unlink, snapshot deletion, or subvolume creation, callers use the declared record/delete/new-name helpers so the existing log tree either stays coherent or is marked for full commit. During mount, recovery code calls `btrfs_recover_log_trees()`. During transaction cleanup, callers free per-root and global log trees through `btrfs_free_log()` and `btrfs_free_log_root_tree()`.

## Dependencies
The header depends on Linux list, VFS inode/dentry types, fscrypt names, and Btrfs transaction types. It forward-declares `struct inode`, `struct dentry`, `struct btrfs_ordered_extent`, `struct btrfs_root`, and `struct btrfs_trans_handle`, while using `struct btrfs_inode`, `struct btrfs_fs_info`, and `struct extent_buffer` through included Btrfs headers.

## Integration Points
This header is the contract between `tree-log.c` and the rest of Btrfs. Fsync code uses `btrfs_log_dentry_safe()` and `btrfs_sync_log()`. Transaction commit/cleanup code uses the free helpers. Mount recovery uses `btrfs_recover_log_trees()`. Rename/link/unlink and subvolume operations use the record/delete/new-name helpers to keep log replay semantics correct.

## Risks
- Callers must interpret `BTRFS_NO_LOG_SYNC`, ordinary negative errors, and `BTRFS_LOG_FORCE_COMMIT` correctly; confusing them can skip required durability work.
- `btrfs_log_ctx` owns lists and a scratch extent buffer, so callers must initialize and release it on the expected paths.
- The full-commit marker is transaction-scoped through `fs_info`; using it with the wrong transaction or ignoring it can commit an unsafe log.
- Pinning a log transaction with `btrfs_pin_log_trans()` must be paired with `btrfs_end_log_trans()` or log sync waiters can be blocked indefinitely.

## Test/Build Signals
Build signals include successful compilation of all users of this header, correct type visibility from the included headers, and no signature drift between declarations and definitions in `tree-log.c`.

Behavioral signals include fsync callers choosing no-sync, log-sync, or full-commit paths correctly; rename/link/unlink callers updating the log or forcing commits; mount recovery finding `btrfs_recover_log_trees()`; and transaction cleanup freeing both per-root and global log trees.
