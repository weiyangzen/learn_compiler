# Research: sources/linux/fs/affs/file.c

## Purpose
Implements AFFS regular file I/O, block mapping, extension-block caching/allocation, FFS address-space operations, OFS data-block read/write handling, truncation, preallocation cleanup, and fsync.

## Important APIs/data structures
- `affs_file_operations` and `affs_file_inode_operations` expose VFS file behavior.
- `affs_aops` handles FFS-style block-mapped files; `affs_aops_ofs` handles OFS files with data headers and `next` links.
- Extension helpers include `affs_get_extblock()`, `affs_grow_extcache()`, and `affs_alloc_extblock()`.
- `affs_get_block()` maps or allocates logical blocks through header/extension block tables.
- `affs_truncate()` frees data and extension blocks past the new size.
- `affs_file_fsync()` flushes file data, inode metadata, and the block device.

## Control flow
Open increments an open count; release truncates if `i_size` diverged from `mmu_private` and frees preallocations when the last opener closes. FFS I/O uses `affs_get_block()` under the extent lock to locate or allocate table entries in the proper extension block. OFS read/write code copies payloads around `struct affs_data_head`, initializes new data blocks, maintains `next` links, and updates checksums. Truncation handles extension cache shrinkage, clears block table entries, frees extension chains, fixes OFS last-block next pointers, updates `i_blkcnt/i_extcnt/mmu_private`, and releases preallocation.

## Dependencies
Depends on bitmap allocation/freeing, checksum helpers, metadata buffer tracking, block/pagecache helpers, direct-I/O helpers, `AFFS_BLOCK`, `AFFS_DATA_HEAD`, and mount flags selecting OFS vs FFS.

## Integration points
`inode.c` assigns `affs_aops` or `affs_aops_ofs` when reading or creating regular files. `dir.c` reuses `affs_file_fsync()` for directory fsync. Bitmap and superblock dirtying connect block allocation to on-disk free-space state.

## Risks
This is the highest-risk AFFS file: extension cache correctness, non-journaled block allocation, OFS header/next/checksum maintenance, and size vs `mmu_private` synchronization can corrupt data on partial failures. Several comments note currently unlocked cache sections or uncertain short-write behavior. Direct I/O refuses writes beyond allocated `mmu_private`, so buffered and direct paths differ.

## Test/build signals
Tests should cover FFS and OFS mounts, sparse/growing writes, direct I/O, mmap reads, truncation to zero and partial block, large files requiring extension blocks, close-after-size-change, fsync persistence, and fsck/checksum validation after remount.
