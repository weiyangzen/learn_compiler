# Research: sources/linux/fs/nilfs2/dat.h

## Purpose
`dat.h` declares the disk address translation API that maps NILFS virtual block numbers to physical disk locations and manages their lifetimes.

## Important APIs/data structures
- `struct nilfs_palloc_req` is forward-declared because most DAT operations are allocator two-phase operations.
- `nilfs_dat_translate()` resolves a virtual block number to a `sector_t`.
- Prepare/commit/abort groups cover allocation, start assignment, lifetime end, and update.
- `nilfs_dat_mark_dirty()`, `nilfs_dat_freev()`, `nilfs_dat_move()`, and `nilfs_dat_get_vinfo()` expose dirtying, free, GC movement, and query behavior.
- `nilfs_dat_read()` instantiates the DAT metadata inode.

## Control flow
The interface enforces transactional call pairs: callers reserve or prepare DAT state, then commit after corresponding bmap or buffer-cache changes succeed, or abort on failure. This is used heavily by direct and B-tree block maps.

## Dependencies
The header needs Linux types, buffer heads, inodes, and NILFS on-disk structures. Implementation coupling includes metadata files, persistent allocation, and shadow maps.

## Integration points
`direct.c`, `btree.c`, `btnode.c`, `gcinode.c`, and `ioctl.c` all include or rely on DAT behavior. Segment construction uses DAT assignment state to write physical block addresses while retaining virtual references.

## Risks
Mispaired prepare/commit/abort calls can corrupt allocator state. Callers must distinguish `-ENOENT` from corruption-converted `-EINVAL` paths when translation fails in bmap lookups.

## Test/build signals
Compile checks should verify all users agree on `struct nilfs_palloc_req`. Runtime coverage should include direct and B-tree mappings in virtual-pointer mode, GC moves, vinfo ioctl queries, and failed allocation unwinds.
