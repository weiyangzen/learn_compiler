# Research: sources/linux/fs/btrfs/tree-mod-log.h

## Purpose

`tree-mod-log.h` declares the public interface for Btrfs tree modification logging. It exposes the sequence blocker type, operation enum, and helper functions that mutation and historical-read paths use to record, rewind, and query tree changes.

The header is the contract between the tree-mod-log implementation and other Btrfs subsystems that need stable old views of internal tree nodes.

## Important APIs and Data Structures

- `struct btrfs_seq_list` represents one active tree-mod-log user. It contains a list node and the sequence number assigned by `btrfs_get_tree_mod_seq()`.
- `BTRFS_SEQ_LIST_INIT(name)` initializes a static or stack sequence-list object with sequence zero.
- `BTRFS_SEQ_LAST` is the maximum `u64` sequence value, used by cleanup as an initial upper bound.
- `enum btrfs_mod_log_op` enumerates recorded mutation kinds: key replace, add, remove, remove while freeing, remove while moving, move keys, and root replace.
- `btrfs_get_tree_mod_seq()` and `btrfs_put_tree_mod_seq()` bracket users that require historical tree state.
- Insert helpers record root replacement, key mutations, freed extent buffers, extent-buffer copies, and key moves.
- Rewind/query helpers include `btrfs_tree_mod_log_rewind()`, `btrfs_get_old_root()`, `btrfs_old_root_level()`, and `btrfs_tree_mod_log_lowest_seq()`.

Forward declarations keep the header narrow: `struct extent_buffer`, `struct btrfs_fs_info`, `struct btrfs_path`, `struct btrfs_root`, and `struct btrfs_seq_list`.

## Control Flow

Callers initialize a `struct btrfs_seq_list` with zero sequence, then call `btrfs_get_tree_mod_seq()` before beginning a historical read. Tree mutation paths call one of the insert helpers as they modify internal extent buffers or roots. The historical reader passes the saved sequence to root lookup or rewind helpers. After it no longer needs old state, it calls `btrfs_put_tree_mod_seq()` so old log records can be reclaimed.

The enum values describe the operation that happened in forward time. The implementation interprets them in reverse when rewinding a buffer.

## Dependencies

The header includes `<linux/list.h>` for `struct list_head` and relies on Btrfs and kernel types provided by includers for `u64` and `bool`. The concrete function definitions depend on extent buffers, roots, filesystem state, and Btrfs path structures declared elsewhere.

## Integration Points

- Btree editing code includes this header to record structural changes.
- Backreference, extent, and root traversal paths use the sequence APIs to obtain consistent historical views.
- Filesystem lifetime and cleanup code can query `btrfs_tree_mod_log_lowest_seq()` to understand the oldest active tree-mod-log user.
- Root lookup paths use `btrfs_get_old_root()` and `btrfs_old_root_level()` to reason about a root at a past tree-mod sequence.

## Risks

- Callers must set `btrfs_seq_list.seq` to zero before first use; otherwise `btrfs_get_tree_mod_seq()` will not add a blocker.
- Every successful sequence acquisition needs a matching put, or log records can accumulate and `BTRFS_FS_TREE_MOD_LOG_USERS` can stay set.
- The operation enum is part of the rewind contract. Adding or reordering operations without updating the implementation would break inverse replay.
- The header exposes lock-state-sensitive helpers: returned extent buffers from rewind/root functions are read-locked according to implementation comments, so callers must follow that ownership contract.

## Test/Build Signals

- Compile signals catch signature mismatches across Btrfs mutation callers and tree-mod-log implementation.
- Static checking should verify all enum operations are handled by the implementation's switch.
- Runtime tests should bracket tree walking with `btrfs_get_tree_mod_seq()` and `btrfs_put_tree_mod_seq()` and verify log cleanup after the final put.
- API misuse signals include growing tree-mod-log memory, stale users flag state, or lock/refcount warnings around returned extent buffers.
