# Research: sources/linux/fs/exfat/super.c

## Purpose
This file implements exFAT superblock lifecycle support: mount option parsing, block-device mount setup, boot-sector validation, root inode creation, statfs reporting, forced shutdown, remount validation, and module registration. It is the bridge between VFS mount/fs_context APIs and the lower exFAT directory, FAT, bitmap, upcase, inode, and NLS helpers declared in the local exFAT headers.

## Important APIs/Data Structures
- `exfat_sops` provides super operations: inode allocation/free, inode write/evict callbacks, `put_super`, `statfs`, `show_options`, and shutdown.
- `exfat_fs_type` registers the filesystem name `exfat` and uses `exfat_init_fs_context`, `exfat_parameters`, `exfat_kill_sb`, `FS_REQUIRES_DEV`, and `FS_ALLOW_IDMAP`.
- `exfat_parameters`, `exfat_param_enums`, and `exfat_parse_param()` define mount options for uid/gid, masks, charset, errors behavior, discard, timestamp policy, and zero-size directory handling.
- `struct exfat_sb_info` is allocated per mount context and stores mount options, boot-sector state, volume geometry, bitmap/upcase state, locks, NLS table, and shutdown flags.
- `exfat_inode_cachep` is the slab cache for `struct exfat_inode_info`; `exfat_inode_init_once()` initializes cache/list/hash fields and the embedded VFS inode.

## Control Flow
Mount begins in `exfat_init_fs_context()`, which allocates and initializes `exfat_sb_info`, seeds default mount options, and installs `exfat_context_ops`. Options are parsed through `exfat_parse_param()`. `exfat_get_tree()` invokes `get_tree_bdev()` with `exfat_fill_super()`.

`exfat_fill_super()` normalizes options, checks discard support, installs superblock flags and operations, then calls `__exfat_fill_super()`. The helper reads and validates the boot sector, verifies the boot region checksum, counts the root directory chain, loads the upcase table and allocation bitmap, verifies the root directory cluster bit, and counts used clusters. On success, `exfat_fill_super()` initializes the inode hash, configures UTF-8 or loaded NLS dentry operations, creates the root inode, fills it through `exfat_read_root()`, hashes it, and creates `sb->s_root`.

Unmount and teardown pass through `exfat_put_super()` for dirty-bit clearing and bitmap/boot buffer release, then `exfat_kill_sb()` and `delayed_free()` for block-super teardown, NLS unload, upcase release, and `sbi` free after RCU. Module init registers caches and the filesystem; module exit unregisters and destroys them.

## Dependencies
The file depends on Linux mount/fs_context, parser, block device, buffer-head, NLS, statfs, and module infrastructure. Local dependencies include `exfat_raw.h` and `exfat_fs.h`, plus lower exFAT helpers such as `exfat_free_bitmap()`, `exfat_count_num_clusters()`, `exfat_create_upcase_table()`, `exfat_load_bitmap()`, `exfat_test_bitmap()`, `exfat_set_bitmap()`, `exfat_count_used_clusters()`, `exfat_count_dir_entries()`, `exfat_make_mode()`, dentry operations, and inode/file operation tables.

## Integration Points
- VFS mount integration is through `fs_context_operations`, `file_system_type`, and `super_operations`.
- exFAT directory/inode integration happens when the root inode receives `exfat_dir_inode_operations` and `exfat_dir_operations`.
- Block-device integration uses `sb_min_blocksize()`, `sb_set_blocksize()`, `sb_bread()`, dirty buffer marking, and synchronous dirty buffer flushing.
- Character-set integration uses mount-time `iocharset` parsing, `load_nls()`, `unload_nls()`, and UTF-8-specific dentry operations.
- Administrative shutdown is exposed through `exfat_force_shutdown()` and `exfat_shutdown()`, freezing/thawing the block device when requested and disabling discard after shutdown.

## Risks
- Boot-sector geometry parsing is security-sensitive: invalid sector sizes, FAT lengths, data offsets, cluster counts, or checksum mismatches must reliably reject bad media.
- `exfat_set_vol_flags()` updates the boot sector synchronously and preserves persistent dirty/media-failure flags; incorrect handling can lose volume health information.
- Remount only allows dynamic changes for options that are not cached in inodes/dentries. Relaxing this can create inconsistent path lookup, ownership, time conversion, or mask behavior.
- Cleanup has multiple partial-mount paths. Bitmap, boot buffer, upcase table, NLS, root inode, and `sbi` ownership must remain balanced across failures.
- The root directory cluster bit is repaired in memory/on disk when found unset, which is intentionally permissive but means corrupt media can still mount with warnings.

## Test/Build Signals
- Build coverage requires `CONFIG_EXFAT_FS` and `CONFIG_EXFAT_DEFAULT_IOCHARSET`.
- Mount tests should cover valid media, bad boot signature/name/checksum, unsupported logical sector sizes, missing NLS charset, discard unsupported devices, UTF-8 vs non-UTF-8 dentries, and remount option rejection.
- Runtime signals include `exfat_err()`/`exfat_warn()` messages for dirty volumes, media failure, invalid boot regions, and failed root initialization.
- Unmount/remount tests should verify dirty flag clearing, RCU-delayed `sbi` release, and no leaks on failures after boot sector, bitmap, upcase, or root inode allocation.
