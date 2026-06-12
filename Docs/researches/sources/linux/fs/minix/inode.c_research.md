# Research: sources/linux/fs/minix/inode.c

## Purpose

This file is the Minix filesystem superblock, inode, address-space, and module lifecycle implementation. It mounts Minix V1, V2, and V3 filesystems; validates their superblocks; wires VFS inode and file operations; reads and writes on-disk inode formats; and routes block mapping and truncation to the version-specific indirect-tree code.

## Important APIs and Data Structures

- `minix_fill_super()` reads the on-disk superblock, determines the Minix version by magic value, initializes `struct minix_sb_info`, reads inode and zone bitmaps, installs `minix_sops`, and creates the root dentry.
- `minix_sops` provides `alloc_inode`, `free_inode`, `write_inode`, `evict_inode`, `put_super`, and `statfs` callbacks.
- `minix_inode_cachep` backs allocation of `struct minix_inode_info`, whose layout is declared in `minix.h`.
- `V1_minix_iget()` and `V2_minix_iget()` translate raw on-disk inode records into VFS `struct inode` fields.
- `V1_minix_update_inode()` and `V2_minix_update_inode()` serialize VFS inode state back to the raw on-disk formats.
- `minix_aops` connects pagecache operations to the filesystem block mapper through `minix_get_block()`.
- `minix_set_inode()` chooses inode operations and file operations by file type.
- `minix_getattr()` fills generic stat data and computes reported block counts using the version-specific `V1_minix_blocks()` or `V2_minix_blocks()`.

## Control Flow

Mounting starts at the registered `minix_fs_type`, whose `init_fs_context` installs `minix_context_ops`. `minix_get_tree()` calls `get_tree_bdev()` with `minix_fill_super()`. The fill path allocates `struct minix_sb_info`, sets a base block size, reads block 1, decodes Minix V1/V2/V3 layout differences, validates bitmap sizing and supported zone size through `minix_check_superblock()`, reads bitmap buffers, marks reserved bitmap bit zero, installs super operations, and obtains the root inode with `minix_iget()`.

Inode lookup flows through `minix_iget()`. It calls `iget_locked()`, returns cached inodes immediately, and dispatches new inodes to `V1_minix_iget()` or `V2_minix_iget()` according to `INODE_VERSION()`. The version-specific readers reject deleted raw inodes, copy mode, uid, gid, link count, size, timestamps, and zone pointers, then call `minix_set_inode()` to bind file, directory, symlink, or special-device behavior.

Writeback enters `minix_write_inode()`, which updates the version-specific raw inode and synchronously writes the containing buffer when requested by `WB_SYNC_ALL`. File data I/O uses `minix_get_block()` to choose `V1_minix_get_block()` or `V2_minix_get_block()`, which are implemented by the indirect-tree files. Write failures beyond `i_size` truncate pagecache and call `minix_truncate()`.

Unmount and eviction clean up bitmap buffers, superblock buffers, metadata buffer-head tracking, pagecache state, and free on-disk inodes when link count reaches zero.

## Dependencies

This file depends on VFS mount and inode infrastructure from `<linux/fs.h>`, block-buffer APIs from `<linux/buffer_head.h>`, writeback and pagecache helpers, module registration, and Minix declarations in `minix.h`. It calls externally defined Minix helpers for raw inode lookup, inode and block allocation, free-space counting, directory operations, file operations, and version-specific block tree routines.

## Integration Points

- Registers the `minix` filesystem type and module alias.
- Exposes `minix_iget()`, `minix_getattr()`, `minix_prepare_chunk()`, `minix_truncate()`, and `minix_set_inode()` to other Minix source files.
- Supplies `minix_aops` to regular files, directories, and symlinks, integrating Minix with generic buffered I/O.
- Uses `page_get_link()` for pagecache-backed symlink reads and `page_symlink()` indirectly through `namei.c`.
- Uses `mmb_*` metadata buffer-head tracking so inode eviction and sync handle indirect metadata buffers.

## Risks

- Superblock validation is the main defense against malformed filesystems; missed bounds could cause invalid bitmap or zone access.
- V1 and V2/V3 inode formats differ in timestamp fields, zone pointer counts, and max sizes, so incorrect version dispatch corrupts metadata.
- `minix_fill_super()` has many failure labels; resource-release ordering must stay consistent when new allocations are added.
- `minix_reconfigure()` mutates on-disk state flags on read-only/read-write remounts and must preserve V3 semantics where `s_state` is absent from the V3 superblock.
- Device inode encoding uses old device-number helpers, so unsupported `rdev` values are rejected earlier in `namei.c`.

## Test and Build Signals

- Compile coverage requires `CONFIG_MINIX_FS` and successful linkage with the Minix directory, bitmap, file, and itree objects.
- Mount smoke tests should cover Minix V1, V1 long-name, V2, V2 long-name, and V3 images.
- Negative mount tests should include unsupported `s_log_zone_size`, too few imap/zmap blocks, invalid first data zone, and invalid root inode.
- Runtime signals include successful `statfs`, regular file read/write, symlink read/write, remount read-only/read-write, inode eviction after unlink, and fsck warnings for unchecked/error-state filesystems.
