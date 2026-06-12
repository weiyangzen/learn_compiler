# Research: sources/linux/fs/befs/linuxvfs.c

## Purpose
This file is the main BeFS VFS integration layer. It registers the filesystem, mounts and validates volumes, allocates inodes, exposes read-only file and directory operations, performs charset conversion, and supports export file handles.

## Important APIs/Data Structures
It defines BeFS `super_operations`, directory `file_operations`, directory `inode_operations`, address-space operations, symlink address-space operations, export operations, `befs_fs_type`, and module init/exit. Important functions include `befs_get_block`, `befs_lookup`, `befs_readdir`, `befs_iget`, `befs_symlink_read_folio`, `befs_parse_param`, `befs_fill_super`, and `befs_statfs`.

## Control Flow
Mounting parses `uid`, `gid`, `iocharset`, and `debug`, allocates `befs_sb_info`, forces read-only mode, reads the superblock at PPC or x86 offset, validates it, sets VFS superblock fields, loads the root inode, and loads an NLS table. Inode loading reads the raw inode block, validates it, populates uid/gid/mode/times/datastream or symlink data, and assigns VFS operations. Directory lookup converts names to UTF-8 if needed and queries the BeFS B+tree; readdir iterates B+tree keys and converts them back to NLS if configured.

## Dependencies
It depends on the BeFS B+tree, datastream, inode validation, superblock validation, low-level I/O, NLS, buffer heads, VFS fs_context, exportfs helpers, and slab inode caches.

## Integration Points
This is the BeFS module entry point via `module_init(init_befs_fs)` and `file_system_type befs_fs_type`. It integrates lower BeFS helpers with generic block read, generic read-only file ops, symlink folios, NFS export handle resolution, and statfs/show_options.

## Risks
Mount cleanup paths must free NLS tables, options, root dentries, and private superblock state correctly. Charset conversions allocate memory and can fail with `-EILSEQ`. `befs_get_parent` uses `i_parent.start` as an inode number, so parent address interpretation is sensitive. The driver is read-only; write attempts through block mapping are rejected.

## Test/Build Signals
Runtime signals include mounting valid clean BeFS images, rejecting dirty or malformed images, listing directories, looking up names with and without `iocharset`, reading regular files and long symlinks, and statfs reporting block counts. Build signals include successful module registration as `befs` and clean inode-cache init/destroy.
