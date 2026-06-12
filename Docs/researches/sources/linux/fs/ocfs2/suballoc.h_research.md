# Research: sources/linux/fs/ocfs2/suballoc.h

## Purpose
This header declares OCFS2's suballocator interface for reserving, claiming, freeing, and checking inode, metadata, and cluster allocation bits. It also defines the allocation context object shared by allocator callers and `suballoc.c`.

## Important APIs and Data Structures
`group_search_t` is the callback type used to search a group descriptor for suitable bits. `struct ocfs2_alloc_context` stores the allocator inode and dinode buffer, owning slot, bits wanted/given, allocation kind (`OCFS2_AC_USE_LOCAL`, `MAIN`, `INODE`, `META`, or `MAIN_DISCONTIG`), chain search state, max-block limit, find-location-only state, and allocation reservation pointer. Inline helpers include `ocfs2_alloc_context_bits_left()`, `ocfs2_which_suballoc_group()`, `ocfs2_cluster_from_desc()`, and `ocfs2_is_cluster_bitmap()`. Declared APIs cover reservation, claim, free, group descriptor validation/read, allocator locking, inode-bit tests, and two-stage inode location/claim flows.

## Control Flow
Callers first reserve an allocator context with a task-specific function such as `ocfs2_reserve_new_metadata()`, `ocfs2_reserve_new_inode()`, or `ocfs2_reserve_clusters()`. They then start or join a journal handle and call a matching claim function to mark bits allocated and receive block/cluster coordinates. Cleanup always flows through `ocfs2_free_alloc_context()` or `ocfs2_free_ac_resource()` to release locks, buffer heads, inodes, and delayed location state. Freeing paths use `ocfs2_free_suballoc_bits()`, `ocfs2_free_dinode()`, `ocfs2_free_clusters()`, or `ocfs2_release_clusters()` depending on whether bits were previously committed or never-used.

## Dependencies
The header depends on OCFS2 superblock, dinode, group descriptor, extent list, extent tree, buffer head, inode, journal handle, and reservation-map types supplied by surrounding OCFS2 headers. Its inline cluster conversions rely on the filesystem block/cluster conversion helpers and `OCFS2_SB()`/`OCFS2_I()` accessors.

## Integration Points
Allocation clients in file growth, directory/inode creation, local allocation, truncate handling, refcount/xattr metadata, and mount/statfs code include this header to reserve and consume allocator resources. Resize code uses `ocfs2_check_group_descriptor()` to validate descriptors without forcing the filesystem readonly. Orphan inode creation uses `ocfs2_find_new_inode_loc()` and `ocfs2_claim_new_inode_at_loc()` as a split interface.

## Risks
The context object carries lock ownership; freeing it incorrectly can leak cluster locks or unlock the wrong allocator. The comment on `ocfs2_reserve_new_metadata()` requires callers to pass an extent-list root, not an arbitrary subtree, or metadata reservation sizing can be wrong. Cluster bitmap helpers assert that the inode is the global bitmap. `ac_find_loc_only` is a special ordering path and should not be used as a general allocation mode.

## Test and Build Signals
Build signals include all allocator users compiling with consistent prototypes, especially `unsigned int` versus `u32` claim sizes and split inode-claim interfaces. Runtime signals include contexts reporting correct remaining bits, allocator locks being released on error paths, correct block group calculation for first and later cluster groups, and resize validation being nonfatal while normal descriptor validation catches corruption.
