# Research: sources/linux/fs/hfs/super.c

## Purpose
Registers the HFS filesystem type, parses mount options, fills the superblock, manages superblock operations, and schedules delayed MDB writeback.

## Important APIs/Data Structures
Defines `hfs_super_operations`, `hfs_context_ops`, `hfs_fs_type`, mount option specs, and module init/exit. Public `hfs_mark_mdb_dirty()` queues delayed MDB commits. Important functions include `hfs_fill_super()`, `hfs_parse_param()`, `hfs_reconfigure()`, `hfs_statfs()`, `hfs_sync_fs()`, and inode cache allocation/free hooks.

## Control Flow
Filesystem context initialization allocates `hfs_sb_info` and defaults options. Parameter parsing fills UID/GID, umasks, partition/session, file type/creator, quiet flag, and NLS tables. Mount initializes locks/work, calls `hfs_mdb_get()`, finds the root catalog record, instantiates the root inode, and installs HFS dentry operations. Sync and delayed work validate counters then call `hfs_mdb_commit()`. Unmount cancels work, marks the MDB clean, releases MDB resources, and frees superblock state.

## Dependencies
Uses VFS fs_context, block-device mounting, NLS loading, HFS MDB/catalog/inode/dentry APIs, xattr handlers, slab inode cache, and workqueues.

## Integration Points
Entry point for mounting `hfs`. It connects all lower-level HFS code to the kernel filesystem registration and VFS superblock lifecycle.

## Risks
Remount to read-write is refused for unclean or locked media but relies on MDB attributes already in memory. Delayed MDB writeback requires cancellation on unmount and explicit flush on fsync. Failed mount cleanup calls `hfs_mdb_put()` even after partial `hfs_mdb_get()` initialization.

## Test/Build Signals
Signals include module load/unload, `mount -t hfs` with options, `statfs`, remount read-only/read-write behavior, fsync-triggered MDB flush, and clean unmount state.
