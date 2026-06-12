# Research: sources/linux/fs/romfs/super.c

## Purpose
This file implements the ROMFS filesystem driver for block-device and MTD-backed read-only images. It wires the VFS mount lifecycle, superblock validation, inode construction, directory lookup, directory iteration, page-cache reads, statfs reporting, and module registration around ROMFS on-disk headers.

## Important APIs/Data Structures
- `romfs_fs_type` exposes the `romfs` filesystem type with `init_fs_context` and `kill_sb`.
- `romfs_context_ops` provides `get_tree` and `reconfigure`; remount always forces `SB_RDONLY`.
- `romfs_super_ops` supplies slab-backed inode allocation, freeing, and statfs.
- `romfs_aops.read_folio` reads file and symlink contents from the image via `romfs_dev_read`.
- `romfs_dir_operations` and `romfs_dir_inode_operations` provide `iterate_shared` and `lookup`.
- `romfs_inode_info` stores metadata size and data offset; `ROMFS_I()` retrieves it.
- `romfs_modemap` and `romfs_dtype_table` translate ROMFS header type bits into VFS modes and directory entry types.

## Control Flow
Mounting enters `romfs_get_tree`, which tries MTD and/or block-device helpers depending on configuration. `romfs_fill_super` sets read-only superblock flags, reads the first 512 bytes, validates magic words, image size, and checksum, prints the image name, computes the root header offset, calls `romfs_iget`, and installs `sb->s_root`.

`romfs_iget` resolves ROMFS hard-link records, measures the filename to compute metadata and data offsets, gets a locked inode keyed by image position, and assigns VFS operations based on the ROMFS file type. Regular files and symlinks use `romfs_read_folio`; directories use `romfs_readdir` and `romfs_lookup`; device-like entries call `init_special_inode`.

Directory reads walk linked ROMFS file headers from the directory `spec` field, emit names, and map hard-link entries to their target inode number. Lookup performs the same list walk and returns a spliced alias for the found inode.

## Dependencies
The file depends on VFS inode, dentry, superblock, file, fs_context, and address-space APIs; block and MTD mount helpers; ROMFS helpers declared through local `internal.h`; endian conversion helpers; slab caches; and module registration APIs.

## Integration Points
It integrates with the ROMFS device abstraction through `romfs_dev_read`, `romfs_dev_strnlen`, `romfs_dev_strcmp`, and `romfs_maxsize`. VFS calls into it for mount, lookup, readdir, read_folio, statfs, remount, and teardown. Module init creates `romfs_i`; module exit unregisters the filesystem and waits for RCU inode frees before destroying the cache.

## Risks
The driver trusts a read-only image after limited validation; malformed header chains can cause read failures or early directory termination. Inode checksum validation is noted as absent in `romfs_iget`. Directory iteration is described as not fully failsafe, relying on read-only media. Size and offset calculations must stay masked and bounded by `romfs_maxsize` to avoid out-of-image access.

## Test/Build Signals
Build coverage comes from `CONFIG_ROMFS_ON_BLOCK` and/or `CONFIG_ROMFS_ON_MTD`, plus module init registration. Runtime signals include mount success, checksum rejection, root inode creation, directory listing, lookup, symlink/file reads, statfs output, and clean unmount across block and MTD backends.
