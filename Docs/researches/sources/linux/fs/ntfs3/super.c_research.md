# Research: sources/linux/fs/ntfs3/super.c

## Purpose
`super.c` implements NTFS3 filesystem registration, mount/remount parsing, superblock initialization, boot-sector validation, special-file loading, proc entries, sync/statfs operations, export operations, discard, and module lifecycle.

## Important APIs/Data Structures
- `ntfs_printk()` and `ntfs_inode_printk()` provide rate-limited NTFS3 messages.
- `ntfs_set_shared()` and `ntfs_put_shared()` share identical upcase tables across mounts.
- `ntfs_fs_parameters[]`, `ntfs_fs_parse_param()`, and `ntfs_fs_reconfigure()` define and apply mount options.
- `ntfs_init_from_boot()` validates the NTFS boot sector and derives geometry, limits, MFT locations, and the template `new_rec`.
- `ntfs_fill_super()` performs the mount sequence and initializes special NTFS files and indexes.
- `ntfs_sops` wires superblock operations: inode allocation/free, eviction, statfs, option display, shutdown, sync, and writeback.
- `ntfs_export_ops` wires NFS export support.
- `ntfs_unmap_meta()` and `ntfs_discard()` handle block alias cleanup and trim.
- `init_ntfs_fs()` and `exit_ntfs_fs()` register/unregister the filesystem and initialize global caches.

## Control Flow
Mount starts through `ntfs_init_fs_context()`, parses options, then `get_tree_bdev()` calls `ntfs_fill_super()`. The fill path loads NLS, parses primary or alternative boot sectors, loads `$Volume`, `$MFTMirr`, `$LogFile`, `$MFT`, `$Bitmap`, `$BadClus`, `$AttrDef`, `$UpCase`, and NTFS3-specific `$Secure`/`$Extend` files when available, then creates the root dentry and proc entries. Error paths release options, inodes, bitmaps, indexes, shared upcase data, and boot-sector copies. Sync writes key metadata inodes, clears dirty state if possible, updates `$MFTMirr`, and flushes the block device when requested.

## Dependencies
This file uses kernel block-device, buffer-head, exportfs, fs_context, fs_parser, module, NLS, procfs, seq_file, and statfs APIs. It depends heavily on internal NTFS3 functions declared in `ntfs_fs.h`, including inode loading, log replay, bitmap initialization, security/reparse/object-id setup, label setting, and state changes.

## Integration Points
- Provides the `file_system_type` named `ntfs3`.
- Allocates `struct ntfs_sb_info` and `struct ntfs_inode` objects used by all other NTFS3 files.
- Connects xattr handlers, dentry operations, super operations, and export operations to VFS.
- Initializes `sbi->upcase`, `sbi->def_table`, bitmap windows, special inodes, and mount options consumed elsewhere.
- Proc files expose volume info and allow label writes through `ntfs_set_label()`.

## Risks
- Mount order is strict; many later steps assume earlier special files and geometry are valid.
- Alternative boot-sector fallback can repair the primary boot, so it must avoid trusting fake or inconsistent metadata.
- Dirty-volume and log-replay checks determine whether read-write mount is allowed.
- Cleanup paths are complex and must avoid double frees or leaking referenced inodes.
- Shared upcase table reference counts are global and spinlock-protected; misuse can leak or free live data.
- Remount rejects charset changes and dirty read-write transitions unless forced, which affects compatibility.

## Test/Build Signals
- Build coverage should include procfs on/off, ACL on/off, LZX/Xpress on/off, and 64-bit clusters.
- Mount tests should cover clean, dirty, replay-needed, forced, read-only, alternative-boot, mismatched sector-size, and oversized-volume cases.
- Statfs, remount, sync, export handle, label proc write, discard, and shutdown paths need runtime coverage.
- Fault-injection tests should target every mount-stage allocation and inode-load failure.
