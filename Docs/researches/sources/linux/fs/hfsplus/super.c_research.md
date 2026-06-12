# Research: sources/linux/fs/hfsplus/super.c

## Purpose
Implements HFS+ filesystem registration, mount setup, remount checks, superblock sync/commit, inode cache allocation, inode lookup, system metadata inode handling, unmount cleanup, and module init/exit.

## Important APIs/Data Structures
Exports `hfsplus_iget()`, `hfsplus_mark_mdb_dirty()`, `hfsplus_prepare_volume_header_for_commit()`, and `hfsplus_commit_superblock()`. Key internal functions include `hfsplus_fill_super()`, `hfsplus_sync_fs()`, `hfsplus_write_inode()`, `hfsplus_system_read_inode()`, `hfsplus_system_write_inode()`, `hfsplus_reconfigure()`, `hfsplus_put_super()`, `hfsplus_get_tree()`, and module init/exit helpers. Important operation tables are `hfsplus_sops`, `hfsplus_context_ops`, and `hfsplus_fs_type`.

## Control Flow
Mount context initialization allocates `hfsplus_sb_info`, fills defaults for new mounts, and installs parse/get_tree/reconfigure/free callbacks. `hfsplus_fill_super()` initializes locks and delayed work, loads NLS tables, reads the wrapper/volume header, validates version and size, sets superblock operations, enforces clean/journaled/locked read-only policy, opens extents/catalog/attributes B-trees, loads allocation and root inodes, creates the VFS root, locates or creates the hidden directory, and marks the volume in-use for writable mounts.

`hfsplus_iget()` initializes HFS+ inode-private fields, then reads either catalog records for user/root CNIDs or volume-header forks for system CNIDs. Writeback first flushes extents, then writes catalog records or system forks. Sync writes metadata mappings, commits the volume header, and optionally flushes the block device. `hfsplus_mark_mdb_dirty()` schedules delayed sync work for mutable volume-header fields. Unmount cancels delayed work, marks the volume clean when writable, syncs, drops metadata inodes/trees, and frees buffers.

## Dependencies
Depends on Linux module, VFS, block-device, fs_context, slab/cache, NLS, RCU, delayed-work, and writeback APIs. It depends on local HFS+ wrapper I/O, B-tree, catalog, inode, xattr, security, attribute-tree-cache, and options functionality declared in `hfsplus_fs.h`.

## Integration Points
`options.c` provides mount parsing and default population used by the fs_context operations. `inode.c` supplies address-space operations, fork import/export, catalog import/export, and file metadata behavior. `ioctl.c` changes volume-header finder info that this file eventually commits. `part_tbl.c` is part of wrapper discovery beneath `hfsplus_read_wrapper()`. `unicode.c` behavior depends on flags set during mount and the dentry operations installed by inode code.

## Risks
Mount policy around unclean, soft-locked, and journaled volumes is critical because writable journal replay is not implemented here; `force` bypasses some protections. The volume-header commit path holds both `vh_mutex` and `alloc_mutex`, so lock ordering must remain consistent. Delayed sync state is protected by `work_lock`; missing cancellation or stale queued work could race unmount. Hidden-directory creation during writable mount touches catalog and security state and must unwind cleanly on error.

## Test/Build Signals
Build signals include module registration, inode cache creation, xattr handler linkage, and fs_context operation compatibility. Runtime signals include successful `mount -t hfsplus`, read-only fallback on unsafe volumes, writable clean mount/unmount updating volume attributes, `statfs` reporting geometry, remount read-write safety behavior, fsync/sync persistence, and module unload after `rcu_barrier()`.
