# Research: sources/linux/fs/ocfs2/uptodate.c

## Purpose
This file implements OCFS2's metadata buffer uptodate cache. Because a buffer head that is locally `uptodate` may still be stale after another cluster node changes the same metadata, OCFS2 tracks per-owner metadata blocks that are safe to trust locally without rereading from disk.

## Important APIs and Data Structures
`struct ocfs2_meta_cache_item` stores one cached block in an rb-tree node. `ocfs2_uptodate_cachep` is the slab cache for tree entries. Public APIs include cache lifecycle (`init_ocfs2_uptodate_cache()`, `exit_ocfs2_uptodate_cache()`, `ocfs2_metadata_cache_init()`, `ocfs2_metadata_cache_purge()`, `ocfs2_metadata_cache_exit()`), owner and I/O locking helpers, state checks (`ocfs2_buffer_uptodate()`, `ocfs2_buffer_read_ahead()`), insertion (`ocfs2_set_buffer_uptodate()`, `ocfs2_set_new_buffer_uptodate()`), and removal (`ocfs2_remove_from_cache()`, `ocfs2_remove_xattr_clusters_from_cache()`). The associated `struct ocfs2_caching_info` stores either a small inline block array or an rb-tree, plus counters, flags, and callback operations.

## Control Flow
Cache initialization records owner-specific operations and starts in inline-array mode. `ocfs2_buffer_uptodate()` first requires the normal buffer-head uptodate bit, then accepts journaled buffers as valid, otherwise checks whether the block is present in the metadata cache. Insertions skip duplicates, append to the inline array while there is room, and switch to an rb-tree by preallocating tree items when the inline array fills. Slow-path insertion allocates outside the cache lock and rechecks whether removals made the fast path available again. Purge resets the visible cache under the owner lock, then frees the copied rb-tree outside that lock. Removal deletes from either the array or rb-tree and frees tree items after unlocking.

## Dependencies
The file depends on OCFS2 caching operations supplied by inode or other metadata owners, Linux buffer-head and JBD state bits, rb-tree APIs, slab allocation, tracepoints, block/cluster conversion helpers for xattr cluster removal, and owner-provided non-sleeping cache locks plus sleeping I/O locks.

## Integration Points
Inode initialization in `super.c` calls `ocfs2_metadata_cache_init()` for inode caching info. Buffer-head I/O paths consult `ocfs2_buffer_uptodate()` and call set/remove helpers after reads, writes, allocation, or invalidation. DLM lock invalidation and inode teardown call purge to discard node-local assumptions after cluster-level metadata changes. Suballocation uses `ocfs2_set_new_buffer_uptodate()` for newly created group descriptors and `ocfs2_remove_from_cache()` when descriptors are invalidated or reclaimed.

## Risks
The cache is a performance hint, not an ownership guarantee; callers must still check normal buffer state and obey cluster locking. Insertion assumes higher-level serialization through `co_io_lock()`, especially for duplicate avoidance and tree expansion. Memory allocation failure during insertion is nonfatal but can degrade performance by forcing rereads. The cache does not shrink from tree mode back to inline mode after removals. Incorrect owner callbacks or missing locks can corrupt the array/tree or validate stale metadata.

## Test and Build Signals
Build coverage requires rb-tree, buffer-head, JBD, slab, and OCFS2 tracepoint support. Runtime signals include cache hits avoiding disk reads after valid metadata reads, purge on lock invalidation, correct transition from inline array to rb-tree, no duplicate block BUGs, successful new-buffer insertion during allocation, and xattr cluster removal deleting all covered blocks. Stress tests should cover concurrent purge versus insertion, allocation failure in the slow path, journaled buffers, readahead checks, and inode teardown with populated trees.
