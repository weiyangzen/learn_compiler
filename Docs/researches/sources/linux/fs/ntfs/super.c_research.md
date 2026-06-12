# Research: sources/linux/fs/ntfs/super.c

## Purpose
This file is the legacy NTFS driver's superblock, mount, remount, shutdown, and module lifecycle implementation. It parses mount options, validates the boot sector, builds `struct ntfs_volume`, loads NTFS system files, installs `super_operations`, registers the `ntfs` filesystem type, and tears the volume down on unmount.

## Important APIs/Data Structures
Key exported or cross-file APIs include `ntfs_handle_error`, `ntfs_set_volume_flags`, `ntfs_clear_volume_flags`, `ntfs_write_volume_label`, `ntfs_force_shutdown`, `get_nr_free_clusters`, and `ntfs_available_clusters_count`. The file owns global caches such as `ntfs_name_cache`, `ntfs_inode_cache`, `ntfs_big_inode_cache`, `ntfs_attr_ctx_cache`, and `ntfs_index_ctx_cache`, plus the driver mutex `ntfs_lock`. `struct ntfs_volume` is populated with geometry, system inode references, upcase/attrdef tables, free-space counters, and mount option state.

## Control Flow
Mounting starts through `ntfs_init_fs_context`, `ntfs_get_tree`, and `ntfs_fill_super`. `ntfs_fill_super` reads and validates the boot sector, parses cluster/MFT/index geometry, creates the bootstrap `$MFT` inode, prepares the default upcase table, allocates per-page bitmap accounting, then calls `load_system_files`. `load_system_files` initializes `$MFTMirr`, `$MFT/$BITMAP`, `$UpCase`, `$AttrDef`, `$Bitmap`, `$Volume`, `$LogFile`, root, hibernation checks, and NTFS 3.x metadata. Successful mounts create `s_root`, compute free MFT records, and queue background free-cluster calculation. Unmount flows through `ntfs_put_super`, commits metadata in dependency order, clears the dirty bit if safe, drops inode references, flushes the block device, and frees volume state.

## Dependencies
The file depends on VFS/fs-context APIs, block device helpers, NLS, workqueues, slab caches, folios/page cache, and NTFS-local modules for inode loading, attribute search, logfile, quota, index, xattrs, EA, bitmap accounting, and upcase generation. `sysctl.h` is used during module init/exit.

## Integration Points
The `file_system_type` named `ntfs` connects this file to the VFS. `ntfs_sops` provides inode allocation, writeback, `put_super`, shutdown, sync, statfs, and mount option display. Mount options become `ntfs_volume` flags that are consumed by name lookup, directory display, allocation, sparse handling, and error policy code elsewhere.

## Risks
The mount path has many staged resources, so cleanup ordering is a major risk. `load_system_files` can deliberately downgrade writeable mounts to read-only for dirty, hibernated, mismatched `$MFTMirr`, or unsupported-flag volumes. Free-space accounting is asynchronous; callers that need it wait on `free_waitq`. Upcase sharing is protected by `ntfs_lock`, and incorrect reference handling would cause leaks or use-after-free. Error handling intentionally underestimates free space on bitmap read failures.

## Test/Build Signals
Build coverage comes from compiling the legacy NTFS driver with and without `DEBUG`, `CONFIG_SYSCTL`, and POSIX ACL support. Runtime signals include successful `mount -t ntfs`, clean `umount`, remount read-only/read-write policy behavior, `statfs` free-space output after the workqueue completes, volume label writes, hibernated-volume refusal, and module init/exit cache/sysctl registration paths.
