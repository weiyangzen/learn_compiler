# Research: sources/linux/fs/freevxfs/vxfs_inode.c

## Purpose
This file loads VxFS inodes from disk into VFS inodes, translates VxFS modes and metadata, assigns VFS operations, and evicts inode page cache state.

## Important APIs/Data Structures
Important APIs are `vxfs_blkiget()`, `vxfs_stiget()`, `vxfs_iget()`, and `vxfs_evict_inode()`. Internal helpers include `vxfs_transmod()`, `dip2vip_cpy()`, and `__vxfs_iget()`. It uses `struct vxfs_dinode`, `struct vxfs_inode_info`, `struct vxfs_sb_info`, and VFS `struct inode`.

## Control Flow
`dip2vip_cpy()` converts disk inode fields into the in-memory VxFS inode and VFS inode, including mode, ownership, timestamps, size, block count, generation, rdev/dotdot, and organization-specific raw data. `vxfs_blkiget()` reads an inode directly from a disk extent through the buffer cache, mainly for mount-time metadata. `__vxfs_iget()` reads an inode through an inode-list mapping and page cache.

`vxfs_iget()` uses `iget_locked()`, fills a new inode from the primary inode list, selects address-space operations by organization, and assigns file/directory/symlink/special inode operations. Immediate symlinks point directly at the inline data; non-immediate symlinks use page symlink operations.

## Dependencies
Dependencies include page-cache helpers from `vxfs_subr.c`, address-space operations from `vxfs_subr.c` and `vxfs_immed.c`, directory operations from `vxfs_lookup.c`, byte-order helpers, buffer-head reads, and generic VFS inode helpers.

## Integration Points
Mount uses `vxfs_blkiget()`, `vxfs_stiget()`, and `vxfs_iget()` to discover metadata and root inode. Directory lookup calls `vxfs_iget()` for found inode numbers. Superblock operations call `vxfs_evict_inode()` on final inode disposal.

## Risks
Risks include stale or malformed inode-list metadata, incorrect mode translation for internal VxFS types, unbounded trust in inline symlink data, and incoherence if `vxfs_blkiget()` were used after mount outside its documented setup role.

## Test/Build Signals
Runtime signals include successful root inode creation, correct regular/directory/symlink behavior, warnings from page read failures in `__vxfs_iget()`, and correct cleanup through `truncate_inode_pages_final()` and `clear_inode()`.
