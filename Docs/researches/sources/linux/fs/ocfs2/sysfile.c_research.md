# Research: sources/linux/fs/ocfs2/sysfile.c

## Purpose
This file implements lookup and caching for OCFS2 system file inodes. System files include global resources such as the global bitmap and local per-slot resources such as journals, inode allocators, local allocators, and quota files.

## Important APIs and Data Structures
The public API is `ocfs2_get_system_file_inode(struct ocfs2_super *osb, int type, u32 slot)`. Internally, `is_global_system_inode()` classifies global online system inode types, `get_local_system_inode()` lazily allocates and indexes the local system inode pointer array, and `_ocfs2_get_system_file_inode()` constructs the system inode name, resolves it under `osb->sys_root_inode`, and loads it with `ocfs2_iget()`. Under `CONFIG_DEBUG_LOCK_ALLOC`, `ocfs2_sysfile_cluster_lock_key[]` gives lockdep distinct classes for system inode cluster locks.

## Control Flow
Callers request a system inode by type and slot. The function chooses either a global cache slot in `osb->global_system_inodes` or a lazily allocated local array indexed by `slot * NUM_LOCAL_SYSTEM_INODES + local_type_offset`. Under `system_file_mutex`, it returns an extra reference to a cached inode if available; otherwise it looks the inode up by name in the system directory, loads it, and stores an additional cache reference. The private lookup path formats the expected system inode name, resolves the block number with `ocfs2_lookup_ino_from_name()`, loads it as a sysfile, and initializes or suppresses lockdep maps for selected system inode types.

## Dependencies
The file depends on OCFS2 system inode naming tables and constants, directory lookup, inode loading, superblock cache arrays, VFS inode references, spinlocks for the local array pointer, a mutex for cache insertion, and optional lockdep APIs. It includes journaling and buffer-head headers indirectly needed by OCFS2 inode/sysfile infrastructure.

## Integration Points
Mount initialization in `super.c` preloads global and local system inodes through this API. The allocator in `suballoc.c` uses it to fetch bitmap, inode allocator, and extent allocator inodes. Quota, journal, local allocation, truncate log, and slot management code depend on cached system inode references remaining valid until `ocfs2_release_system_inodes()` drops them.

## Risks
The local system inode array is allocated lazily with `GFP_NOFS`; allocation failure intentionally falls back to uncached lookup, which can increase repeated lookup cost. Slot and type arguments are asserted for local lookups; invalid callers can hit `BUG_ON()`. Cache insertion depends on `system_file_mutex` to avoid duplicate stored references. Lockdep is disabled for some system inode locks because they are not process-owned, so lock-order bugs there may be harder to diagnose.

## Test and Build Signals
Build signals include successful compilation with and without `CONFIG_DEBUG_LOCK_ALLOC`. Runtime signals include successful loading of all required system inodes during mount, repeated calls returning referenced cached inodes, correct behavior across multiple slots, graceful uncached lookup when local cache allocation fails, and clean reference release during unmount. Negative tests should cover missing system directory entries and invalid quota feature combinations that skip unneeded quota system inodes.
