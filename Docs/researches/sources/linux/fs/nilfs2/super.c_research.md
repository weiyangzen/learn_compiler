# Research: sources/linux/fs/nilfs2/super.c

## Purpose

`super.c` implements NILFS module setup, slab cache lifecycle, superblock operations, mount/reconfigure parsing, filesystem loading integration, checkpoint/snapshot attachment, superblock commit/cleanup, resize, statfs, freeze/unfreeze, and filesystem type registration.

It is the VFS and module boundary for the listed NILFS subset.

## Important APIs/Data Structures

- Global caches:
  - `nilfs_inode_cachep`
  - `nilfs_transaction_cachep`
  - `nilfs_segbuf_cachep`
  - `nilfs_btree_path_cache`
- Logging/error APIs:
  - `__nilfs_msg()`
  - `__nilfs_error()`
- Inode allocation/free:
  - `nilfs_alloc_inode()`
  - `nilfs_free_inode()`
- Superblock write/update:
  - `nilfs_sync_super()`
  - `nilfs_set_log_cursor()`
  - `nilfs_prepare_super()`
  - `nilfs_commit_super()`
  - `nilfs_cleanup_super()`
- Resize and secondary superblock movement:
  - `nilfs_resize_fs()`
  - `nilfs_move_2nd_super()`
- VFS super operations: put, sync, freeze, unfreeze, statfs, show options.
- Mount parsing uses `struct nilfs_fs_context`, `nilfs_param_spec`, and `nilfs_parse_param()`.
- Checkpoint/snapshot helpers:
  - `nilfs_attach_checkpoint()`
  - `nilfs_attach_snapshot()`
  - `nilfs_checkpoint_is_mounted()`
  - root dentry helpers
- Filesystem context and type:
  - `nilfs_get_tree()`
  - `nilfs_reconfigure()`
  - `nilfs_init_fs_context()`
  - `nilfs_fs_type`
- Module lifecycle:
  - cache init/destroy
  - `init_nilfs_fs()`
  - `exit_nilfs_fs()`

## Control Flow

Mount setup allocates `the_nilfs`, initializes it, installs parsed mount options, fills superblock operations and export operations, loads on-disk NILFS state, attaches the latest checkpoint root, attaches the log writer for read-write mounts, obtains the root dentry, creates sysfs state through load-time helpers, marks the filesystem dirty for read-write mounts, and returns an active root.

Snapshot mounts require `cp=` and read-only mode. The code verifies the checkpoint is a snapshot, attaches that checkpoint, and returns a separate root dentry. Existing superblocks are reused when possible, with busy-tree checks and reconfiguration handling.

Superblock commits prepare a chosen primary/secondary superblock, update timestamps and log cursor fields, compute CRCs, write one or both superblocks, optionally fallback to the alternate superblock after I/O error, and update protection sequence for recent segments.

Remount to read-only syncs and cleans the superblock. Remount to read-write rechecks read-only compatible features, attaches the log writer, and marks the superblock dirty. Freeze writes a clean state; unfreeze marks the filesystem active/dirty again.

Resize locks segment construction, resizes sufile state, constructs a segment, moves the secondary superblock, updates device size and segment count in both superblocks, commits both, and only then resets the allocatable segment range.

Module init creates slab caches, initializes sysfs, and registers `nilfs2`; module exit destroys caches, exits sysfs, and unregisters the filesystem.

## Dependencies

This file includes the listed `nilfs.h`, `mdt.h`, `page.h`, `sufile.h`, `segment.h`, and `segbuf.h`, plus Linux module, block-device, VFS, writeback, mount, fs-context, parser, CRC, and seq-file APIs. It also includes local NILFS headers for metadata and tree loading that are not part of this work item but are referenced through declarations.

## Integration Points

- `segment.c` supplies transaction cache use, log-writer lifecycle, segment construction, sync, and cleanup behavior.
- `segbuf.c` uses the segment-buffer cache created here.
- `namei.c` exports `nilfs_export_ops`, installed as `sb->s_export_op`.
- `sufile.c` is used for resize, segment counts, and allocation range updates.
- `mdt.h` participates in freeing metadata inodes through `nilfs_free_inode()`.
- `nilfs.h` declares many of the functions implemented here for use across the filesystem.

## Risks

- Superblock dual-copy handling is subtle. `nilfs_prepare_super()` repairs broken magic by copying from the alternate, and `nilfs_sync_super()` may fall back on write failure.
- Error handling can mark the filesystem error state, remount read-only, or panic depending on mount options.
- Reconfigure must avoid changing snapshot checkpoint options on remount and must preserve consistent read-only/read-write writer state.
- Resize ordering protects the secondary superblock from log writes until movement completes. Reordering allocation-range reset would risk overwriting it.
- Snapshot/root dentry lifetime must coordinate with root reference counting and busy-tree checks.
- Cache destruction requires `rcu_barrier()` before destroying the inode cache.
- `nilfs_detach_log_writer()` during unmount may flush pending dirty files; superblock cleanup must happen while the filesystem is still writable.

## Test/Build Signals

- Build success validates superblock operation signatures, fs_context parser definitions, cache constructors, and filesystem registration.
- Mount tests should cover read-write, read-only, snapshot `cp=`, invalid `cp=0`, unsupported options, and existing-superblock reuse.
- Remount tests should cover RO to RW, RW to RO, unsupported read-only-compatible features, and incomplete recovery state.
- Superblock tests should verify CRC updates, dual-superblock commit, fallback after primary write error, and clean/dirty state transitions on mount/unmount/freeze.
- Resize tests should verify sufile resize integration, secondary-superblock relocation, segment count updates, and allocation-range reset.
