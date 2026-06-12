# Research: sources/linux/fs/ufs/cylinder.c

## Purpose
`cylinder.c` manages the in-memory cache of UFS cylinder group metadata and bitmaps. It loads cylinder group blocks, writes back rotor state, releases cached buffers, and maintains an LRU-style cache when not all groups can stay loaded.

## Important APIs/Data Structures
- `ufs_read_cylinder()` loads one cylinder group into an allocated `ufs_cg_private_info` slot.
- `ufs_put_cylinder()` writes rotor fields back and releases extra buffers for a cached group.
- `ufs_load_cylinder()` returns a cached cylinder group, loading or promoting it as needed.
- `struct ufs_cg_private_info`, `struct ufs_cylinder_group`, `s_cgno[]`, and `s_ucpi[]` form the cache.

## Control Flow
Reading a cylinder group uses the already-read first cylinder group block from `s_ucg[cgno]`, then reads remaining fragments into the `ufs_buffer_head`. It copies frequently used fields into CPU-native private info. Failure releases buffers already read and marks the cache slot empty.

`ufs_load_cylinder()` first checks for a most-recent hit, then for direct-index caching when the group count is small, otherwise promotes existing cached groups to the front or evicts the least recently used group before reading a new one.

## Dependencies
This file depends on UFS superblock private geometry, cylinder group location macros, endian helpers, `ubh_*` buffer helpers, and error/panic utilities.

## Integration Points
`balloc.c` and `ialloc.c` call `ufs_load_cylinder()` before mutating block/inode bitmaps or cylinder summaries. `ufs_put_super()` in the wider UFS superblock code releases cached groups using these helpers.

## Risks
Cache slot ordering and `s_cgno[]` correctness are critical; a mismatched slot can mutate the wrong cylinder group. `ufs_put_cylinder()` writes rotor values opportunistically, so dirtying behavior affects allocation heuristics. Partial read failures must release only buffers acquired in this call.

## Test/Build Signals
Tests should mount filesystems with fewer and more than `UFS_MAX_GROUP_LOADED` cylinder groups, allocate/free across many groups to exercise LRU promotion and eviction, and inject read failures for later cylinder-group fragments. Build signals include `DEBUG` logging and `ubh_*` helper linkage.

