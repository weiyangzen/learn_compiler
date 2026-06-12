# Research: sources/linux/fs/ufs/super.c

## Purpose
This file implements UFS filesystem registration, mount-context parsing, superblock discovery and validation, UFS flavor setup, mount/remount behavior, filesystem statistics, NFS export hooks, superblock synchronization, and inode-cache lifetime management.

## Important APIs/Data Structures
The main operation tables are `ufs_super_ops`, `ufs_export_ops`, `ufs_context_ops`, and `ufs_fs_type`. `struct ufs_fs_context` stores parsed `ufstype` and `onerror` options before mount or remount. `struct ufs_sb_info` and `struct ufs_sb_private_info` hold live UFS state, cylinder-summary data, byte order, flavor flags, delayed sync work, and private locks.

Key functions include `ufs_fill_super()`, `ufs_reconfigure()`, `ufs_sync_fs()`, `ufs_mark_sb_dirty()`, `ufs_put_super()`, `ufs_statfs()`, `ufs_error()`, `ufs_panic()`, `ufs_warning()`, `ufs_read_cylinder_structures()`, and `ufs_setup_cstotal()`.

## Control Flow
Mount starts through `ufs_get_tree()` and `get_tree_bdev()`, then `ufs_fill_super()` allocates `ufs_sb_info` and `ufs_sb_private_info`, applies flavor defaults, chooses initial fragment/superblock sizes, reads the superblock with `ubh_bread_uspi()`, detects byte order by checking magic values, retries for NeXT/OpenStep superblock bases when needed, validates fragment/block sizes, checks clean-state fields, copies on-disk geometry into `uspi`, calculates derived masks/shifts/limits, loads the root inode, and reads cylinder structures for read-write mounts.

Option parsing uses fs-parameter tables for `ufstype=` and `onerror=`, rejecting conflicting or remount-time `ufstype` changes. Remount first syncs, locks the UFS superblock state, then either writes cylinder summaries and marks read-only or, when write support and flavor allow it, reloads cylinder structures before clearing `SB_RDONLY`.

Synchronization updates `fs_time`, Sun-style `fs_state`, and cylinder-summary totals. Dirty superblocks queue delayed sync work guarded by `work_lock`. Unmount writes internal state when writable, cancels delayed work, releases superblock buffers, frees private structures, and clears `s_fs_info`.

## Dependencies
The file uses Linux mount APIs (`fs_context`, `fs_parser`, `get_tree_bdev()`), block-buffer I/O, slab caches, workqueues, exportfs helpers, seq-file option display, and VFS superblock operations. It relies on UFS byte-order helpers in `swab.h`, on-disk structures and macros in `ufs_fs.h`, utility buffer helpers in `util.h`, and inode/directory helpers declared in `ufs.h`.

## Integration Points
The module registers the `ufs` filesystem type and provides NFS file-handle conversion via generic inode file handles. `ufs_fill_super()` is the integration hub for UFS on-disk metadata, VFS root creation, export operations, statfs, writeback, and inode cache allocation. `ufs_mark_sb_dirty()` is called by other UFS code when superblock-level changes need delayed persistence.

## Risks
Mount correctness depends on selecting the exact UFS flavor, byte order, superblock offset, and read-write support combination; the file warns that wrong `ufstype` can corrupt filesystems. Error paths must release partially read superblock/cylinder buffers and private allocations. Cylinder summary writeback assumes `s_csp`, `s_ucg`, and cached cylinder-private structures are consistent. Delayed work must be canceled on teardown to avoid use-after-free. `ufs_read_cylinder_structures()` reads every cylinder group for writable mounts, so malformed geometry can amplify I/O and cleanup complexity.

## Test/Build Signals
Build signals include `CONFIG_UFS_FS_WRITE`, `CONFIG_UFS_DEBUG`, module init/exit, and fs-context API compatibility. Runtime test signals include mounting each supported flavor read-only and supported writable flavors read-write, remounting both directions, running `statfs`, exercising NFS export handles, forcing dirty superblock sync, and validating behavior on clean, active, bad, and fsck-needed images.
