# Research: sources/linux/fs/jffs2/super.c

## Purpose
`super.c` registers the JFFS2 filesystem with Linux, handles fs_context parsing, initializes superblock-level VFS operations, owns the inode slab cache, supports NFS export helpers, and performs module init/exit cleanup.

## Important APIs And Data Structures
- VFS operation tables: `jffs2_super_operations`, `jffs2_export_ops`, `jffs2_context_ops`, and `jffs2_fs_type`.
- Mount helpers: `jffs2_parse_param()`, `jffs2_reconfigure()`, `jffs2_fill_super()`, `jffs2_get_tree()`, and `jffs2_init_fs_context()`.
- Lifecycle helpers: `jffs2_put_super()`, `jffs2_kill_sb()`, `init_jffs2_fs()`, and `exit_jffs2_fs()`.
- Inode cache helpers: `jffs2_alloc_inode()`, `jffs2_free_inode()`, and `jffs2_i_init_once()`.
- Mount options include compressor override and reserved-pool size.

## Control Flow
Module init validates on-medium structure sizes with `BUILD_BUG_ON()`, creates the JFFS2 inode cache, initializes compressors and slab caches, and registers the filesystem type.

Mount setup allocates a `struct jffs2_sb_info` in `jffs2_init_fs_context()`, parses `compr=` and `rp_size=` options, then `get_tree_mtd()` calls `jffs2_fill_super()`. Fill-super stores the MTD pointer, validates reserve-pool size, initializes JFFS2 locks and wait queues, sets VFS operation tables, noatime, xattr handlers, optional ACL flag, and delegates deeper filesystem construction to `jffs2_do_fill_super()`.

Sync and unmount paths flush the write buffer under `alloc_sem`. `jffs2_put_super()` releases summaries, inode caches, raw refs, block arrays, flash resources, xattr subsystem state, and syncs the MTD. `jffs2_kill_sb()` stops GC for writable mounts, kills the MTD superblock, and frees `c`.

## Dependencies
- Uses Linux module, VFS, fs_context, fs_parser, MTD superblock, exportfs, and seq_file APIs.
- Depends on `compr.h` and `nodelist.h` for compressors, JFFS2 state, xattr handlers, and fill/remount/statfs/evict helpers.
- Calls write-buffer and summary helpers through `os-linux.h` declarations.

## Integration Points
- Establishes `sb->s_fs_info`, `c->mtd`, and `c->os_priv`, which all listed files rely on.
- Mount options affect `nodemgmt.c` reserved-pool logic and `write.c` compressor behavior.
- `jffs2_sync_fs()` and `jffs2_put_super()` flush pending write-buffer data from `wbuf.c`.
- NFS export callbacks resolve inodes through `jffs2_iget()`.

## Risks
- Mount-option reconfiguration mutates active mount options under `alloc_sem`; compressor and reserved-pool users must respect that synchronization.
- Unmount cleanup order matters: pending write buffers and summaries must be flushed before refs, blocks, and flash resources are freed.
- `jffs2_get_parent()` assumes directory inode `pino_nlink` contains the parent ino.
- Structure size `BUILD_BUG_ON()` failures signal incompatible on-flash ABI assumptions.

## Test And Build Signals
- Build signals include module init size assertions and option tables conditional on compressor configs.
- Mount tests should cover `compr=none/lzo/zlib` where configured, `rp_size`, remount/reconfigure, read-only versus writable unmount, and sync flushing.
- Export tests should validate file-handle to inode/parent resolution for directories.
