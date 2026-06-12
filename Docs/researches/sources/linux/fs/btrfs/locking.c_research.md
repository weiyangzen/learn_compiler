# Research: sources/linux/fs/btrfs/locking.c

## Purpose
This file implements Btrfs extent-buffer tree locking, root-node lock acquisition helpers, optional lockdep class assignment for btree buffers, and the Btrfs DREW lock. The tree-lock portion wraps `extent_buffer->lock` rwsems with Btrfs-specific tracing, lock owner debug state, nesting classes, and root-node retry semantics.

## Important APIs/Data Structures
- Public tree-lock APIs are `btrfs_tree_lock_nested`, `btrfs_tree_unlock`, `btrfs_tree_read_lock_nested`, `btrfs_tree_read_unlock`, `btrfs_try_tree_read_lock`, `btrfs_unlock_up_safe`, `btrfs_lock_root_node`, `btrfs_read_lock_root_node`, and `btrfs_try_read_lock_root_node`.
- Lockdep support uses static `btrfs_lockdep_keyset` entries keyed by root objectid and btree level.
- Debug builds update `extent_buffer->lock_owner` through `btrfs_set_eb_lock_owner`.
- DREW APIs are `btrfs_drew_lock_init`, `btrfs_drew_write_lock`, `btrfs_drew_try_write_lock`, `btrfs_drew_write_unlock`, `btrfs_drew_read_lock`, and `btrfs_drew_read_unlock`.

## Control Flow
For tree reads, `btrfs_tree_read_lock_nested()` optionally samples a timestamp for tracepoints, takes `down_read_nested()`, then emits a trace event. `btrfs_try_tree_read_lock()` attempts `down_read_trylock()` and traces only on success. `btrfs_tree_read_unlock()` traces and releases the rwsem.

For tree writes, `btrfs_tree_lock_nested()` traces timing, takes `down_write_nested()`, records the current pid as owner in debug builds, and emits the lock trace. `btrfs_tree_unlock()` clears the owner and releases the write side.

Root-node helpers repeatedly grab a referenced root node, reset lockdep class when requested, lock it, and verify it is still `root->node`. If the root changed concurrently, they unlock and free the stale buffer and retry; the try-read variant returns `ERR_PTR(-EAGAIN)` instead of blocking when the read lock is unavailable.

The DREW lock uses two atomics and two wait queues. Writers succeed only when there are no readers; readers increment their reader count first, then wait for active writers to drain. The memory barriers after atomic increments and the wakeups on last reader/writer preserve visibility between both sides.

## Dependencies
This file depends on kernel rwsem, spin/wait/atomic primitives, scheduler timing, tracepoints, lockdep, and `extent_buffer` definitions. Btrfs dependencies include root object IDs, tree levels, paths, `btrfs_root_node()`, buffer reference release, root state flags, and trace event definitions.

## Integration Points
- Btree search/update code uses the tree-lock wrappers for all extent-buffer locking.
- `btrfs_set_buffer_lockdep_class()` is called when reading or allocating buffers so lockdep can distinguish root type and level.
- `btrfs_unlock_up_safe()` is used by path-manipulation code after btree searches when higher-level locks can be dropped.
- Snapshot and writeback coordination uses `btrfs_drew_lock` to provide A-B exclusion without excluding same-side operations.

## Risks
- Lockdep keysets assume `BTRFS_MAX_LEVEL == 8`; changing max tree height requires updating this static setup.
- Root-node helpers must compare the locked buffer against `root->node` after locking to avoid returning a lock on a stale root.
- `btrfs_unlock_up_safe()` ignores normal search-slot lock retention rules and must only be used when no more upper-tree updates are needed.
- DREW lock fairness favors readers; writer starvation is possible if readers keep arriving.
- Missing memory barriers in DREW acquisition/release would permit readers and writers to observe stale counters and violate exclusion.

## Test/Build Signals
- `CONFIG_DEBUG_LOCK_ALLOC` builds validate lockdep key setup and class assignment.
- `CONFIG_BTRFS_DEBUG` builds exercise lock owner tracking and assert helpers.
- Stress tests should run concurrent btree COW, split/balance, snapshot, and root replacement paths under lockdep.
- DREW behavior should be covered by snapshot/writeback concurrency tests that verify reader-reader and writer-writer coexistence while reader-writer exclusion holds.
