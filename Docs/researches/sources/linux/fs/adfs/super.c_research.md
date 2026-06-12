# Research: sources/linux/fs/adfs/super.c

## Purpose
Implements ADFS filesystem registration, mount option parsing, superblock probing/filling, inode-cache management, statfs, and remount behavior.

## Important APIs/data structures
- `adfs_param_spec`, `adfs_parse_param()`, and `adfs_show_options()` handle `uid`, `gid`, `ownmask`, `othmask`, and `ftsuffix`.
- `adfs_sops` provides inode allocation/freeing, inode writeback, `put_super`, `statfs`, and option display.
- `adfs_probe()`, `adfs_validate_bblk()`, and `adfs_validate_dr0()` locate and validate disc records.
- `adfs_fill_super()` constructs the live superblock and root inode.
- `adfs_fs_type` registers the `adfs` block filesystem.

## Control flow
Mount setup allocates an `adfs_sb_info`, applies default or parsed options, and calls `get_tree_bdev()`. `adfs_fill_super()` sets flags/magic/time granularity, probes the boot-block disc record then a fallback sector-0 record, reads the map, selects F or F+ directory operations based on `format_version`, adjusts name length for filetype suffixes, creates the root inode, and installs it as `s_root`. Unmount frees the map and superblock info. Remount syncs the filesystem and structure-copies new options into the live superblock info.

## Dependencies
Depends on `dir_f.h`, `dir_fplus.h`, ADFS map/inode/dentry helpers, Linux `fs_context`, block-device helpers, slab caches, and VFS superblock operations.

## Integration points
This is the entry point for the ADFS module. It wires together map reading, directory format selection, root object fabrication, inode cache allocation, and writeback through `adfs_sops`.

## Risks
Mount probing changes block size based on disc-record sector size and tries two validation strategies; invalid size or idlen fields must not leak partially initialized state. `adfs_reconfigure()` structure-copies superblock info, so adding fields with ownership semantics would require care. `ftsuffix` alters name length and can affect dentry behavior.

## Test/build signals
Builds as the `adfs` module or built-in filesystem. Runtime signals include mount success for boot-block and sector-0 disc-record layouts, correct `/proc/mounts` option display, `statfs` values from map data, and clean unmount without buffer/map leaks.
