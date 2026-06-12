# Research: sources/linux/include/linux/fs/super_types.h

## Purpose
`super_types.h` defines the core VFS superblock data model, freeze state, superblock operation callbacks, and public/internal `SB_*` flag constants.

## Important APIs/Data Structures
`struct super_block` holds filesystem identity, root dentry, operation tables, quota/export/xattr hooks, freeze writers, block or MTD backing state, fsnotify state, encryption/verity hooks, writeback error state, LRUs, pins, namespace ownership, and private `s_fs_info`. `struct super_operations` defines inode lifecycle, writeback, sync, freeze/thaw, statfs, mount display, quota, shrinker, device removal, shutdown, and `report_error()` callbacks. `struct sb_writers` tracks freeze level, counts, owner, and per-level rwsems. `enum freeze_holder` identifies userspace/kernel/exclusive/nestable freezes.

## Control Flow
Filesystems populate `super_block` and `super_operations`; VFS then calls callbacks during inode allocation/destruction, sync, mount display, freeze/thaw, unmount, and error reporting.

## Dependencies
It includes dirent, errseq, list/LRU, uid/gid, UUID, percpu-rwsem, workqueue, and quota headers, while forward-declaring most VFS collaborators.

## Integration Points
This is the contract shared by VFS, individual filesystems, block/MTD backing code, fsnotify, fscrypt, fsverity, quota, exportfs, and fserror.

## Risks
Field ownership is strict; comments warn that some fields are VFS-only. Misusing `s_iflags` or freeze counts can affect namespace exposure, writeback, sync, or freeze safety.

## Test/Build Signals
Compile coverage comes from nearly every filesystem. Runtime signals include mount/unmount, syncfs writeback errors, quota behavior, freeze/thaw tests, fsnotify watchers, and fserror reporting.
