# Research: sources/linux/fs/omfs/inode.c

## Purpose
This file implements OMFS inode, superblock, mount-option, statfs, writeback, eviction, and module registration logic. It reads on-disk super/root blocks, initializes in-memory filesystem state, loads and writes inodes, manages checksums and mirrored system blocks, parses mount options, and registers the `omfs` filesystem type.

## Important APIs and Data Structures
- Exported helpers: `omfs_bread()`, `omfs_new_inode()`, `omfs_iget()`, and `omfs_sync_inode()`.
- Superblock operations in `omfs_sops`: write inode, evict inode, put super, statfs, and show options.
- `struct omfs_mount_options` carries parsed uid/gid/dmask/fmask mount options.
- `omfs_param_spec` defines `uid`, `gid`, `umask`, `dmask`, and `fmask` fs-context parameters.
- `omfs_fs_type` registers the block-device filesystem with `.init_fs_context`, `.kill_sb`, and `.parameters`.
- `struct omfs_sb_info` is allocated in `omfs_fill_super()` and stored in `sb->s_fs_info`.

## Control Flow
- Mount setup begins with `omfs_init_fs_context()`, which allocates default mount options from current credentials and umask.
- `omfs_get_tree()` calls `get_tree_bdev()`, which invokes `omfs_fill_super()` for block devices.
- `omfs_fill_super()` reads block 0, validates `OMFS_MAGIC`, extracts block sizes, mirror count, root inode, and total block count, validates ranges, sets the effective system block size, reads the root block, loads bitmap metadata through `omfs_get_imap()`, installs super operations, loads the root inode with `omfs_iget()`, and creates the root dentry.
- `omfs_iget()` loads an inode block, validates its self pointer, fills uid/gid/timestamps/mode/size, and installs file or directory operation tables based on on-disk type.
- `omfs_new_inode()` allocates mirrored inode blocks, initializes ownership, operation tables, timestamps, size, hash insertion, and dirty state.
- `__omfs_write_inode()` reads the current on-disk inode block, updates header fields, type, size, ctime, checksums, writes the primary buffer, and copies it to mirror blocks when configured.
- `omfs_evict_inode()` truncates page cache, clears the VFS inode, frees regular-file extents for unlinked files, and clears inode bitmap bits.

## Dependencies
- Linux VFS, fs_context, fs_parser, writeback, buffer-head, seq_file, credentials, slab/vmalloc, and module APIs.
- CRC-ITU-T for OMFS inode header/body checksums.
- OMFS bitmap allocation/loading, directory operation tables, file operation tables, and on-disk structures.
- Block-device mounting through `get_tree_bdev()` and `kill_block_super()`.

## Integration Points
- `Kconfig` selects `CRC_ITU_T` and `BUFFER_HEAD`, and the Makefile links this file into `omfs.o`.
- Directory and file modules depend on `omfs_bread()`, `omfs_iget()`, `omfs_new_inode()`, and `omfs_sync_inode()`.
- Bitmap state loaded here is consumed by allocation and statfs code.
- The module entry/exit functions register and unregister the filesystem type.

## Risks
- `omfs_fill_super()` frees `sbi` directly on failure but does not always clear `sb->s_fs_info` on that error path, unlike `omfs_put_super()`.
- `omfs_get_imap()` has a no-bitmap path for `s_bitmap_ino == ~0ULL`, but allocation code expects `s_imap` to exist. ReplayTV no-bitmap support may be incomplete in this file subset.
- `omfs_evict_inode()` clears two blocks for every inode instead of using `s_mirrors`, while allocation uses `s_mirrors`; this may be wrong when mirror count is not 2.
- `omfs_iget()` does not reject unknown on-disk inode types after the switch; an inode with an unrecognized type could be unlocked without valid operations.
- Writeback mirrors copy raw buffers after checksum update; failures in mirror writes are only reported when synchronous writeback is requested.

## Test and Build Signals
- Build should validate fs-context parser APIs, module registration, and super operation signatures.
- Mount tests should cover valid OMFS images, bad superblock magic, invalid block/sysblock sizes, invalid block counts, invalid bitmap inode, invalid cluster size, and root inode load failure.
- Runtime tests should cover uid/gid/mask mount options, statfs free counts, inode creation/writeback/sync, mirror writes, eviction after unlink, and remount option display.
