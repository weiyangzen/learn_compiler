# Research: sources/linux/fs/btrfs/defrag.h

## Purpose

`defrag.h` declares the public Btrfs defragmentation entry points for file data, metadata roots, and auto-defrag queue management. It also provides the cancellation helper used by defrag loops.

## Important APIs/Data Structures

- Forward declarations cover `file_ra_state`, `btrfs_inode`, `btrfs_fs_info`, `btrfs_root`, `btrfs_trans_handle`, and `btrfs_ioctl_defrag_range_args`.
- `btrfs_defrag_file()` defragments a file range described by ioctl arguments, optionally limited by transaction age and maximum sectors.
- `btrfs_auto_defrag_init()` and `btrfs_auto_defrag_exit()` manage auto-defrag slab-cache lifetime.
- `btrfs_add_inode_defrag()` queues an inode for auto-defrag with an extent-size threshold.
- `btrfs_run_defrag_inodes()` drains queued auto-defrag inode work for a filesystem.
- `btrfs_cleanup_defrag_inodes()` frees queued auto-defrag records.
- `btrfs_defrag_root()` defragments a metadata root's leaves.
- `btrfs_defrag_cancelled()` currently reports cancellation when the current task has a pending signal.

## Control Flow

The header exposes two primary defrag flows. File defrag callers pass an inode, readahead state, range arguments, a `newer_than` transaction threshold, and a maximum-sector budget to `btrfs_defrag_file()`. Metadata callers pass a root to `btrfs_defrag_root()`. Auto-defrag users initialize the subsystem at module setup, queue inodes with `btrfs_add_inode_defrag()`, drain queued inodes with `btrfs_run_defrag_inodes()`, clean pending entries during teardown or unmount, and destroy the cache at module exit.

Long-running defrag loops can call `btrfs_defrag_cancelled()` to stop on a pending signal.

## Dependencies

The header includes `linux/types.h` and `linux/compiler_types.h` for fixed-width types and init/cold annotations. It deliberately forward-declares most Btrfs and VFS types to keep the interface light.

The implementation in `defrag.c` supplies all declared functions and depends on C-tree, transaction, extent IO, delalloc, file item, superblock, and compression code.

## Integration Points

- Ioctl or user-triggered defrag paths call `btrfs_defrag_file()`.
- Auto-defrag queue producers call `btrfs_add_inode_defrag()` when fragmented inode data should be revisited.
- Background or transaction-related workers call `btrfs_run_defrag_inodes()`.
- Unmount/teardown paths call `btrfs_cleanup_defrag_inodes()` and wait for running defrag as needed.
- Metadata maintenance calls `btrfs_defrag_root()` for root leaf locality.
- Defrag loops use `btrfs_defrag_cancelled()` for cooperative interruption.

## Risks

- `btrfs_defrag_cancelled()` ignores its `fs_info` argument and only checks `signal_pending(current)`, so filesystem-specific cancellation policy must be enforced by callers.
- Callers must supply a valid `file_ra_state` to `btrfs_defrag_file()`; the implementation asserts it.
- The range argument type is only forward-declared here, so callers need the ioctl definition from the appropriate header before constructing options.
- Auto-defrag init must run before queue insertion; exit must not race with active users of the slab cache.

## Test/Build Signals

- Build coverage should confirm all declarations match `defrag.c`.
- Init/exit tests can validate slab-cache creation and destruction through `btrfs_auto_defrag_init()` and `btrfs_auto_defrag_exit()`.
- Runtime tests should cover cancellation via pending signals, file defrag argument validation, auto-defrag queue draining, cleanup of pending entries, and metadata root defrag invocation.
