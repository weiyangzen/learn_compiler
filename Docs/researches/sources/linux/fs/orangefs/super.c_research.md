# Research: sources/linux/fs/orangefs/super.c

## Purpose

This file implements OrangeFS superblock, mount, remount, unmount, inode-cache, export-handle, and statfs support. It bridges VFS mount context operations with OrangeFS userspace mount operations and manages OrangeFS-specific superblock and inode private state.

## Important APIs/Data Structures

- `orangefs_init_fs_context()` allocates and initializes `struct orangefs_sb_info_s` for a mount context.
- `orangefs_get_tree()` sends `ORANGEFS_VFS_OP_FS_MOUNT`, creates an anonymous superblock, fills it, registers it, and returns the root dentry.
- `orangefs_fill_sb()` installs superblock operations, xattr handlers, dentry operations, block limits, BDI, root inode, export operations, and root dentry.
- `orangefs_kill_sb()` performs VFS superblock teardown, sends `ORANGEFS_VFS_OP_FS_UMOUNT`, removes the OrangeFS superblock from the global list, and frees private data.
- `orangefs_remount()` replays mount information to userspace client-core and optionally queries feature flags.
- `orangefs_inode_cache_initialize()` and `orangefs_inode_cache_finalize()` manage the OrangeFS inode slab cache.
- `orangefs_fh_to_dentry()` and `orangefs_encode_fh()` implement export file-handle conversion.
- Global state includes `orangefs_superblocks`, `orangefs_superblocks_lock`, and `orangefs_features`.

## Control Flow

Mount setup starts in `orangefs_init_fs_context()`, then `orangefs_parse_param()` records options such as `acl`, `intr`, and `local_lock`. `orangefs_get_tree()` validates the device source, allocates a mount op, sends it to userspace, rejects null fsids, creates an anonymous superblock, and calls `orangefs_fill_sb()`. After the root is live, it stores the source name, clears `mount_pending`, adds the private superblock to the global list, queries feature flags for newer userspace, and pins the root dentry in the filesystem context.

Unmount calls `kill_anon_super()`, sends a userspace unmount request, removes the private superblock from the global list unless suppressed by mount-failure handling, waits through `orangefs_request_mutex` to avoid races with remount-all, and frees `s_fs_info`. Statfs and remount both follow the common OrangeFS operation pattern: allocate an op, fill request fields, call `service_operation()`, consume downcall data, and release the op.

## Dependencies

The file depends on `protocol.h`, `orangefs-kernel.h`, and `orangefs-bufmap.h`. It uses Linux fs context parsing, superblock operations, dentry root creation, anonymous superblock setup, exportfs callbacks, slab caches, seq_file mount option display, and BDI setup. It relies on OrangeFS helpers such as `orangefs_iget()`, `orangefs_inode_setattr()`, `service_operation()`, `op_alloc()`, `op_release()`, and xattr/dentry operation tables.

## Integration Points

`orangefs_s_ops` connects VFS superblock operations to OrangeFS inode allocation, freeing, writeback, statfs, mount option display, and drop behavior. `orangefs_export_ops` allows file-handle encoding and decoding for export-style consumers. The inode cache constructor initializes the per-inode xattr semaphore used by `xattr.c`. The xattr handler table from `xattr.c` is attached to every OrangeFS superblock.

## Risks

Mount failure handling is delicate because `orangefs_get_tree()` sometimes needs userspace unmount and sometimes relies on `orangefs_kill_sb()`. The global superblock list is protected by a spinlock, but teardown also coordinates with `orangefs_request_mutex`. Feature negotiation depends on `orangefs_userspace_version`. File-handle encoding stores handles and fsids in fixed word slots, so length/type checks must remain strict.

## Test/Build Signals

Build signals include successful construction of the OrangeFS filesystem type with fs_context support and the inode cache usercopy region. Runtime signals include mounting with and without options, remount option changes, `df`/statfs output, unmount cleanup, client-core restart remounts, feature negotiation with newer userspace, and export file-handle encode/decode of root and non-root inodes.
