# Research: sources/linux/fs/ocfs2/inode.c

## Purpose
Implements OCFS2 inode lifecycle handling: inode lookup and population from dinodes, VFS flag synchronization, clustered deletion and orphan wipe logic, inode metadata validation and filecheck repair, inode block reads, and metadata-cache callbacks.

## Important APIs/data structures
- `ocfs2_iget()` and `ocfs2_ilookup()` locate inodes by dinode block number using `iget5_locked()` with `ocfs2_find_actor()` and `ocfs2_init_locked_inode()`.
- `ocfs2_populate_inode()` maps an on-disk `struct ocfs2_dinode` into the VFS `struct inode` and `struct ocfs2_inode_info`.
- `ocfs2_evict_inode()`, `ocfs2_delete_inode()`, `ocfs2_wipe_inode()`, and `ocfs2_remove_inode()` drive final inode cleanup.
- `ocfs2_mark_inode_dirty()` and `ocfs2_refresh_inode()` synchronize metadata between VFS inode fields and dinode fields.
- `ocfs2_validate_inode_block()` and filecheck-specific helpers validate or repair dinode blocks.
- `ocfs2_inode_caching_ops` adapts inode-private locking and ownership to the OCFS2 metadata cache layer.

## Control flow
Cold inode lookup builds `ocfs2_find_inode_args`, initializes lock resources, optionally takes open and metadata cluster locks, reads the dinode through the metadata cache or raw synchronous I/O, validates it, then calls `ocfs2_populate_inode()`. Population chooses file, directory, symlink, or special inode operations, installs address-space operations, sets system/bitmap/quota flags, initializes lock resources, and seeds directory allocation reservations.

Eviction writes the inode, then either truncates page cache or enters clustered delete if link count is zero or the inode may be orphaned. Delete blocks signals, synchronizes with NFS export lookup, locks the inode, verifies orphan state, tries to upgrade the open lock to prove no other node has the inode live, truncates data and directory index/xattr/refcount resources, removes the orphan entry, clears valid/orphaned dinode flags, frees the dinode, and marks `OCFS2_INODE_DELETED`.

Validation first checks metadata ECC and basic link/mode state, then verifies dinode signature, block number, valid flag, filesystem generation, suballocator slot, inline-data bounds, chain-list invariants, and refcount location. Filecheck repair can reset block number, generation, extent-list next-free count, and ECC when safe.

## Dependencies
This file depends on OCFS2 allocation, directory, DLM glue, extent map, file, heartbeat, journal, namei, suballocator, superblock, symlink, sysfile, uptodate cache, xattr, refcount tree, tracing, filecheck, and buffer-head I/O helpers. It uses Linux VFS inode/page-cache/quota APIs, JBD2 handles, lockdep classes, and metadata ECC support.

## Integration points
VFS inode cache lookup, getattr revalidation, eviction, file attribute ioctl paths, truncate/unlink/orphan recovery, journaled metadata updates, and metadata-cache read/write paths all enter here. Journal recovery uses `OCFS2_FI_FLAG_ORPHAN_RECOVERY` and filecheck uses `OCFS2_FI_FLAG_FILECHECK_*` to alter read and validation behavior. Other OCFS2 modules use `INODE_CACHE()` plus `ocfs2_inode_caching_ops` to journal inode-owned metadata.

## Risks
Deletion depends on precise lock ordering across NFS sync, inode metadata, orphan directory, open lock, and inode allocator locks; mistakes can deadlock or double-free dinodes. Skipping inode wipe because another node still holds the open lock leaves cleanup to later orphan recovery. Filecheck repair is intentionally narrow and refuses invalid signatures, missing valid flags, read-only emergency state, and JBD-owned buffers. Clearing an inode asserts that locks, I/O markers, unwritten extents, open counts, and metadata cache items are gone, so leaked users surface as hard failures.

## Test/build signals
Build coverage needs OCFS2 with quota, xattr, refcount, filecheck, JBD2, and DLM glue symbols available. Runtime signals include successful mount inode reads, `stat`/getattr revalidation across nodes, unlink of open files followed by orphan recovery, filecheck check/fix results, fsync transaction tracking, and no `mlog_bug_on_msg()` failures during `clear_inode`.
