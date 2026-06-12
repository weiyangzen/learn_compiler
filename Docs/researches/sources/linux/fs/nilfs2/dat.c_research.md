# Research: sources/linux/fs/nilfs2/dat.c

## Purpose
`dat.c` implements the disk address translation metadata file, mapping NILFS virtual block numbers to physical disk block numbers with checkpoint lifetime information.

## Important APIs/data structures
- `struct nilfs_dat_info` extends metadata-file state with a persistent allocator cache and shadow map.
- Allocation/update APIs: `nilfs_dat_prepare_alloc()`, `commit_alloc()`, `abort_alloc()`, `prepare_update()`, `commit_update()`, and `abort_update()`.
- Lifetime APIs: `nilfs_dat_prepare_start()`, `commit_start()`, `prepare_end()`, `commit_end()`, and `abort_end()`.
- Operational APIs: `nilfs_dat_translate()`, `nilfs_dat_move()`, `nilfs_dat_mark_dirty()`, `nilfs_dat_freev()`, and `nilfs_dat_get_vinfo()`.
- `nilfs_dat_read()` initializes the DAT inode, allocator, shadow map, B-tree node cache, and raw inode state.

## Control flow
DAT allocation reserves a persistent allocator entry, gets the entry block, initializes lifetime to `[1, max)` with no physical block, commits the allocator, and dirties metadata. Starting a block write fills `de_start` and `de_blocknr`. Ending a lifetime validates against the current checkpoint number, either sets `de_end` or frees entries with no physical block. Updates are two-phase old-end plus new-alloc operations. Translation reads the entry block, uses a frozen buffer when appropriate outside GC, and returns `-ENOENT` when `de_blocknr` is zero. GC movement freezes the old entry buffer before installing a new physical block so non-GC translation can still see the committed address.

## Dependencies
The file depends on `mdt.c` for metadata initialization, dirtying, shadow maps, and frozen buffers; `alloc` persistent allocator helpers; NILFS checkpoint numbers through `nilfs_mdt_cno()`; and on-disk DAT entry structures.

## Integration points
`direct.c` and `btree.c` allocate, update, mark, translate, and assign virtual block numbers through DAT. `btnode.c` and `gcinode.c` translate virtual node/data blocks for reads. `ioctl.c` exposes vinfo, virtual block freeing, and GC movement paths.

## Risks
DAT is central to copy-on-write consistency; failures in prepare/commit/abort ordering can leak virtual block numbers or expose uncommitted physical addresses. The checked source text contains a duplicated `nilfs_dat_commit_entry(dat, req);` after the `else` in `nilfs_dat_commit_end()`, which would deserve build and behavior review. Lifetime validation reports metadata corruption when start checkpoint exceeds the current checkpoint.

## Test/build signals
Runtime tests should include virtual block allocation, translation before and after segment assignment, GC `nilfs_dat_move()`, cleaner frees, shadow-map restore after aborted construction, and corruption cases with zero or invalid lifetimes.
