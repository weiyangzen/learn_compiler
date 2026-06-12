# Research: sources/linux/fs/erofs/super.c

## Purpose

This file is the EROFS filesystem mount, superblock, option parsing, export, and module lifecycle implementation. It allocates EROFS inodes, validates on-disk superblocks, discovers extra devices, configures mount modes such as DAX, fscache, file-backed I/O, and page-cache sharing, and wires the filesystem into VFS through `file_system_type`, `fs_context_operations`, and `super_operations`.

## Important APIs/Data Structures

- `erofs_fs_type` registers the public `erofs` filesystem with `.init_fs_context = erofs_init_fs_context` and `.kill_sb = erofs_kill_sb`.
- `erofs_sops` supplies `.put_super`, `.alloc_inode`, `.free_inode`, `.evict_inode`, `.statfs`, and `.show_options`.
- `struct erofs_sb_info` is allocated in `erofs_init_fs_context()` and becomes `sb->s_fs_info`; it carries mount options, device table state, block geometry, root/packed/metabox inode numbers, DAX handles, fscache state, and sysfs naming inputs.
- `struct erofs_dev_context` and `struct erofs_device_info` hold the IDR of external device slots, opened block/file handles, fscache cookies, DAX devices, offsets, and block counts.
- `erofs_read_metadata()` is a shared helper for length-prefixed variable metadata aligned to 4 bytes.
- `erofs_export_ops` implements NFS/export lookup using encoded 64-bit EROFS nids plus generation values.

## Control Flow

- Module initialization runs through `erofs_module_init()`: validate layout definitions, create the inode slab, initialize the shrinker, compressed-data subsystem, sysfs, inode sharing, and finally register the filesystem.
- Mount context creation begins in `erofs_init_fs_context()`, which allocates `erofs_sb_info`, initializes the extra-device IDR and rwsem, installs default options, and attaches `erofs_context_ops`.
- `erofs_fc_parse_param()` handles mount options including `user_xattr`, `acl`, `cache_strategy`, `dax`, `device`, `fsid`, `domain_id`, `directio`, `fsoffset`, and `inode_share`.
- `erofs_fc_get_tree()` chooses block-device, nodev/fscache, or file-backed mounting. File-backed mode opens the source file after a block-device probe returns `-ENOTBLK`.
- `erofs_fc_fill_super()` sets read-only VFS flags, establishes block size and backing device info, reads the superblock, initializes compressed-cache support, loads packed/metabox/root inodes, registers the shrinker, initializes xattr prefixes, sets the sysfs name, and registers per-superblock sysfs files.
- Unmount cleanup is split between `erofs_put_super()` for live superblock teardown and `erofs_kill_sb()` for final VFS destruction and `erofs_sb_info` freeing.

## Dependencies

- VFS mount APIs: `fs_context`, `get_tree_bdev_flags()`, `get_tree_nodev()`, `super_setup_bdi()`, `super_set_sysfs_name_*()`, exportfs, and `super_operations`.
- Block/file backing helpers: `bdev_file_open_by_path()`, `filp_open()`, `sb_set_blocksize()`, `fs_dax_get_by_bdev()`, and `fs_put_dax()`.
- EROFS internals from `internal.h` and `xattr.h`, including metadata buffers, inode lookup, device mapping, fscache helpers, compressed-data initialization, sysfs registration, shrinker hooks, and inode-share hooks.
- Kernel CRC32C for optional superblock checksum validation.

## Integration Points

- VFS calls this file for mount setup, remount/reconfigure, superblock stats, option display, inode allocation/freeing, and eviction.
- `xattr.c` is connected through `erofs_xattr_handlers`, `erofs_xattr_prefixes_init()`, and `erofs_xattr_prefixes_cleanup()`.
- `zdata.c` and `zutil.c` are initialized via `z_erofs_init_subsystem()`, `z_erofs_init_super()`, `erofs_init_shrinker()`, and related exit paths.
- `sysfs.c` is invoked after a successful root setup through `erofs_register_sysfs()` and during teardown through `erofs_unregister_sysfs()`.
- Device-table parsing feeds later logical-to-physical mapping because `erofs_scan_devices()` populates external device handles and total block accounting.

## Risks

- Mount error unwinding spans multiple subsystems. A failure after packed/metabox inode acquisition, shrinker registration, or sysfs setup must be paired with the right VFS cleanup path.
- Feature flag validation is security-critical: unknown incompatible features, invalid 48-bit fields, bad metabox self-references, unsupported compression, and mismatched external devices all reject the mount.
- File-backed mounting explicitly rejects stacked filesystems to avoid kernel stack recursion; changes to this logic could reintroduce unsafe nesting.
- DAX, fscache, file-backed I/O, inode sharing, and fsoffset combinations have explicit incompatibilities and alignment requirements.
- `erofs_read_metadata()` trusts on-disk length fields after allocation checks; callers must validate semantic bounds for each metadata type.

## Test/Build Signals

- Build signal: successful compilation requires all optional configuration branches for ZIP, XATTR, POSIX ACL, ONDEMAND, PAGE_CACHE_SHARE, FS_DAX, and BACKED_BY_FILE to type-check.
- Mount signal: valid EROFS images should log the root nid and show expected options through `/proc/mounts`.
- Negative mount tests should cover bad magic, checksum mismatch, unsupported block sizes, unknown incompatible features, malformed device tables, invalid metabox nid, and unsupported compression when ZIP is disabled.
- Runtime teardown signal: repeated mount/unmount with compressed files, xattrs, external devices, file-backed sources, and fscache should leave no leaked inodes, DAX refs, fscache cookies, sysfs kobjects, or shrinker entries.
