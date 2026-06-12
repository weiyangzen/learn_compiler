# Research: sources/linux/fs/ext2/inode.c

## Purpose
This file implements ext2 inode block mapping, indirect-block allocation, iomap support, buffered address-space operations, DAX writeback hooks, truncation, inode read/write from disk, attribute changes, eviction, and file operation selection.

## Important APIs/Data Structures
- `ext2_get_block()` maps logical file blocks to physical blocks for buffer-head users.
- `ext2_iomap_ops` exposes `ext2_iomap_begin()` and `ext2_iomap_end()` for direct I/O, DAX, and fiemap.
- `ext2_aops` and `ext2_dax_aops` provide address-space operations for buffered and DAX inodes.
- `Indirect` captures an indirect-block chain element: pointer location, stored key, and owning buffer head.
- `ext2_iget()` loads an on-disk inode into VFS/ext2 in-memory state.
- `ext2_write_inode()` and `__ext2_write_inode()` serialize inode state back to disk.
- `ext2_setattr()`, `ext2_getattr()`, `ext2_setsize()`, and `ext2_fiemap()` implement VFS attribute/extent operations.

## Control Flow
Block mapping translates a logical block with `ext2_block_to_path()`, walks the direct/single/double/triple-indirect chain with `ext2_get_branch()`, and returns existing contiguous mappings when possible. If creation is needed, it takes `truncate_mutex`, rereads unstable chains, initializes reservation state if needed, chooses an allocation goal, computes needed indirect and direct blocks, allocates a detached branch, zeroes DAX blocks before exposure, splices the branch into the tree, updates allocation hints, and returns the mapped block count.

Iomap begin wraps `ext2_get_blocks()` and emits mapped or hole iomaps. Direct writes to holes inside `i_size` return `-ENOTBLK` to force buffered fallback. Buffered address-space operations use mpage/block helpers with `ext2_get_block()`.

Truncation computes the first block beyond the new size, locks mapping invalidation and `truncate_mutex`, detaches partially shared indirect branches, frees right-side subtrees and whole indirect trees, discards reservations, and updates inode size/times/dirty state. Inode load/write convert between little-endian ext2 disk fields and VFS fields, handling 32-bit UID/GID policy, large-file feature promotion, fast symlinks, special device encoding, xattr block validation, and operation table selection.

## Dependencies
The file depends on time, highuid, pagemap, DAX, block device, quotas, writeback, buffer heads, mpage, fiemap, iomap, namei, UIO, and local ext2 ACL/xattr headers. It calls block allocation/freeing from `balloc.c`, inode freeing from `ialloc.c`, directory/file operation tables, xattr deletion, superblock error/update helpers, and metadata-buffer helpers.

## Integration Points
- `file.c` uses `ext2_iomap_ops`, `ext2_aops`, DAX aops, `ext2_write_failed()`, `ext2_fsync()`, and file operation selection.
- `dir.c` uses `ext2_get_block()` to allocate directory storage.
- `namei.c` relies on `ext2_iget()`, `ext2_set_file_ops()`, and attribute operation hooks.
- `ialloc.c` initializes new inode fields that this file later writes to disk.
- Superblock code supplies geometry, feature flags, and error handling used during inode/block operations.

## Risks
- Indirect-block chain verification is race-sensitive. Truncate and block allocation must coordinate via `truncate_mutex` and `i_meta_lock` to avoid exposing freed or partially initialized blocks.
- DAX allocation must zero blocks before splicing them into the tree to prevent stale data exposure.
- Direct I/O hole handling must continue to fall back to buffered writes for non-extent filesystems.
- Truncation must detach and free partial branches in the correct order to avoid leaks or freeing live blocks.
- Inode serialization must correctly manage large-file feature bits, UID/GID high halves, special device encoding, and deleted-inode `dtime` semantics.

## Test/Build Signals
- Mapping tests should cover direct, single-, double-, and triple-indirect blocks; contiguous mapping; sparse holes; allocation failure; and truncate races.
- I/O tests should cover buffered write failure cleanup, direct I/O fallback, DAX zeroing/writeback, fiemap ranges, and bmap.
- Inode tests should cover load/write of regular files, directories, fast/slow symlinks, special files, large files, deleted inode stale detection, and corrupt xattr block pointers.
- Locking/race tests should stress concurrent write allocation, truncate, eviction, and direct/DAX I/O.
