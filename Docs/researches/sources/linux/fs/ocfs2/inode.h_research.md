# Research: sources/linux/fs/ocfs2/inode.h

## Purpose
Defines OCFS2's inode-private state, inode flags, inode lookup/update prototypes, metadata-cache helpers, and small inline utilities used throughout the filesystem.

## Important APIs/data structures
- `struct ocfs2_inode_info` embeds the VFS inode and stores dinode block number, lock resources, allocation/xattr semaphores, spinlock-protected state, metadata cache, extent map, JBD2 inode, directory hints, allocation reservation, fsync transaction ids, and quota pointers.
- `OCFS2_I()` converts a VFS inode to OCFS2-private state.
- `INODE_CACHE()` exposes the inode metadata cache.
- `OCFS2_INODE_*` flags describe system files, journals, bitmap inodes, deleted inodes, remote orphan hints, direct-I/O orphan entries, and local wipe behavior.
- `OCFS2_FI_FLAG_*` flags control `ocfs2_iget()` for system files, orphan recovery, and filecheck check/fix modes.
- Inline helpers include `ocfs2_inode_sector_count()`, `cache_info_to_inode()`, and `ocfs2_is_refcount_inode()`.

## Control flow
The header has no runtime flow, but it shapes call flow by exposing `ocfs2_iget()`, `ocfs2_evict_inode()`, inode refresh/dirty routines, block validation/read helpers, and the caching-operations object. Callers use `OCFS2_I()` and `INODE_CACHE()` to pass inode state to DLM, journal, allocation, and buffer-cache code.

## Dependencies
It includes `extent_map.h` and relies on forward declarations or includes from surrounding OCFS2 headers for lock resources, caching info, allocation reservations, JBD2 inode, quota structures, and kernel VFS types.

## Integration points
Included by nearly all OCFS2 source files that manipulate inodes, including journal, locks, mmap, local allocation, ioctl, and move-extents code. The flag definitions are shared with orphan recovery, direct I/O, journal inode setup, and inode deletion paths.

## Risks
Most fields have specific locking rules: `ip_lock` protects open count, cluster count, flags, attributes, and I/O marker lists; `ip_alloc_sem` serializes extent allocation changes; recovery code owns `ip_next_orphan`. Misusing those fields outside the expected lock context can corrupt cluster-visible metadata or cause deadlocks. `ocfs2_inode_sector_count()` assumes cluster count and cluster-size fields are already coherent.

## Test/build signals
Header changes are exercised by building all OCFS2 modules that include it. Useful compile signals include missing declarations for lock/cache/allocation structures and incompatible prototypes for inode read, dirty, or validation helpers. Runtime signals come from inode lookup, eviction, fsync, orphan recovery, and refcounted-file operations.
