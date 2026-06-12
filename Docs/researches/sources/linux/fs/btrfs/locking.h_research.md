# Research: sources/linux/fs/btrfs/locking.h

## Purpose
This header defines the Btrfs tree-locking interface, lockdep annotation macros, tree-lock nesting classes, transaction-state wait annotations, and the `btrfs_drew_lock` structure. It centralizes how Btrfs code names, acquires, releases, and asserts locks around extent buffers and wait-event state.

## Important APIs/Data Structures
- `BTRFS_WRITE_LOCK` and `BTRFS_READ_LOCK` encode path lock state for generic unlock helpers.
- `enum btrfs_lock_nesting` defines lockdep subclasses for normal locking, COW blocks, left/right adjacent nodes, split blocks, and new roots.
- `enum btrfs_lockdep_trans_states` names transaction wait-state lockdep maps.
- Lockdep macros include `btrfs_might_wait_for_event`, `btrfs_lockdep_acquire`, `btrfs_lockdep_release`, inode lockdep annotations for io_uring, and transaction-state acquire/release helpers.
- Public tree-lock functions and inline wrappers are declared for read, write, try-read, root-node lock, and path unlock operations.
- `struct btrfs_drew_lock` stores reader/writer atomics and wait queues for double-reader-writer-exclusion locking.

## Control Flow
Callers use inline `btrfs_tree_lock()` and `btrfs_tree_read_lock()` for normal nesting, or the `_nested` variants when a btree operation needs a specific lockdep subclass. `btrfs_tree_unlock_rw()` dispatches to the read or write unlock routine based on the path lock marker and bugs on invalid markers.

Lockdep wait-event macros model wait conditions as rwsems: waiters briefly acquire the map as writers, while condition updaters acquire it as readers around signaling. Inode lockdep macros are specialized for io_uring encoded I/O, where code can intentionally return to userspace with the inode rwsem held until task-work completion.

## Dependencies
The header includes kernel atomic, waitqueue, lockdep, and percpu counter support plus Btrfs `extent_io.h`. It forward declares core Btrfs and extent-buffer structures to keep inclusion manageable.

## Integration Points
- Btree manipulation code uses the nesting enum to silence false lockdep positives for known safe adjacent/COW/new-root lock orders.
- Transaction and ordered-extent wait paths use the lockdep map macros to express dependencies that normal wait queues cannot model.
- io_uring encoded read completion uses the inode lockdep acquire/release helpers declared here.
- `locking.c` implements the declared functions and DREW lock operations.

## Risks
- `BTRFS_NESTING_MAX` must remain within `MAX_LOCKDEP_SUBCLASSES`; the static assertion catches over-expansion.
- Incorrect nesting class selection can hide real deadlocks or create noisy false positives.
- The lockdep macros are no-op-like annotations for behavior but important for diagnostics; removing them can make concurrency bugs harder to detect.
- `btrfs_tree_unlock_rw()` assumes path lock values are exactly the local read/write constants.

## Test/Build Signals
- Lockdep-enabled builds should compile the static assertion and exercise the annotation macros.
- Debug builds should compile tree-lock assertion helpers against `extent_buffer->lock`.
- Runtime lockdep tests should cover btree COW, adjacent node operations, root promotion, transaction state waits, ordered-extent waits, and io_uring encoded read completion.
