# Research: sources/linux/fs/ext4/extents.c

## Purpose

`extents.c` is the main ext4 extent-tree implementation. It validates and traverses on-disk extent trees, maps logical file blocks to physical blocks, allocates new extents, splits and merges initialized/unwritten extents, removes extents for truncate and hole-punch operations, implements fallocate range operations, provides fiemap reporting support, swaps extent ownership between inodes, and contains fast-commit replay repair helpers.

The file coordinates three persistent concerns:

- On-disk extent metadata integrity, including headers, index blocks, extent entries, metadata checksums, and journal dirties.
- Data mapping semantics for holes, written extents, unwritten extents, delayed allocation interaction, bigalloc cluster accounting, and direct-I/O completion.
- Synchronization with the in-memory extent status cache in `extents_status.c`, especially when caching mapped/hole ranges or invalidating stale cache entries around structural changes.

## Important APIs and Data Structures

- `struct ext4_ext_path`: path from inode root to leaf. Each level stores a header pointer, current index or extent pointer, optional buffer head, depth, physical block, and max depth. Most tree operations either consume or return a path.
- `struct ext4_extent_header`, `struct ext4_extent`, `struct ext4_extent_idx`: on-disk extent tree nodes and entries. The file reads and writes these through helper macros from `ext4_extents.h`.
- `struct ext4_map_blocks`: block mapping request/result object used by `ext4_ext_map_blocks()` and conversion paths.
- `struct partial_cluster`: state used while freeing ranges on bigalloc filesystems so partial physical clusters are not freed while still shared.
- Public or cross-file entry points include `ext4_find_extent()`, `ext4_ext_insert_extent()`, `ext4_ext_map_blocks()`, `ext4_ext_remove_space()`, `ext4_ext_truncate()`, `ext4_fallocate()`, `ext4_fiemap()`, `ext4_get_es_cache()`, `ext4_swap_extents()`, `ext4_clu_mapped()`, and replay helpers such as `ext4_ext_replay_update_ex()`.
- KUnit exports at the end expose selected internal helpers: `ext4_ext_space_root_idx_test()`, `ext4_split_convert_extents_test()`, `__ext4_ext_dirty`, `ext4_ext_zeroout`, extent status helpers, mapping helpers, and extent insertion/find functions.

## Control Flow

Tree validation starts with `ext4_ext_check_inode()` and `__ext4_ext_check()`. These verify extent magic, depth, max entries, entry count, entry ordering, extent physical block validity, index block validity, and metadata checksums for non-root nodes. `__read_extent_tree_block()` reads an extent block, validates it, sets `buffer_verified`, and optionally caches leaf extents into the extent status tree.

Traversal is centered on `ext4_find_extent()`. It starts at the inode extent header, descends index nodes with `ext4_ext_binsearch_idx()`, reads child blocks, then searches the leaf with `ext4_ext_binsearch()`. The returned path may be reused, but the function drops old buffer refs and reallocates if the tree depth has grown.

Insertion starts in `ext4_ext_insert_extent()`. It first tries to merge the new extent with neighboring extents unless split-nomerge flags are set. If the target leaf has room, it inserts by shifting leaf entries. If the leaf is full, it may use space in the next leaf or call `ext4_ext_create_new_leaf()`, which may split nodes with `ext4_ext_split()` or grow the tree with `ext4_ext_grow_indepth()`. After insertion it corrects parent index boundaries with `ext4_ext_correct_indexes()`, dirties the leaf, and may collapse a shallow tree back into the inode through `ext4_ext_try_to_merge_up()`.

Mapping starts in `ext4_ext_map_blocks()`. It finds the closest extent, returns existing initialized mappings directly, routes unwritten extents through `ext4_ext_handle_unwritten_extents()`, reports holes for lookup-only callers through `ext4_ext_determine_insert_hole()`, or allocates blocks via the multiblock allocator. New allocations are inserted into the extent tree and returned through `map->m_pblk`, `map->m_len`, and flags such as `EXT4_MAP_NEW`, `EXT4_MAP_MAPPED`, and `EXT4_MAP_UNWRITTEN`.

Unwritten conversion is handled by `ext4_ext_convert_to_initialized()`, `ext4_split_convert_extents()`, `ext4_convert_unwritten_extents_endio()`, and `convert_initialized_extent()`. The code tries cheap adjacent-transfer fast paths first, then falls back to splitting into up to three extents. If splitting fails due to space or quota pressure and zeroout is allowed, it can zero portions of the physical extent and convert state with fewer metadata changes.

Removal starts with `ext4_ext_remove_space()`. It may split the right boundary of a punched range, then walks the tree from right to left and calls `ext4_ext_rm_leaf()` for leaf entries. `ext4_remove_blocks()` handles physical block freeing and bigalloc partial-cluster decisions. Empty index nodes are removed with `ext4_ext_rm_idx()`, and truncating to zero resets root depth and max entries.

Fallocate dispatch enters `ext4_fallocate()`. It validates unsupported encrypted or write-zeroes modes, locks the inode, waits for DIO, converts inline data, and routes to allocation, punch hole, collapse range, insert range, zero range, or write-zeroes handling. `ext4_collapse_range()` removes a block range and left-shifts later extents. `ext4_insert_range()` grows `i_size`/`i_disksize`, optionally splits at the insertion point, invalidates the ES cache after the insertion point, and right-shifts later extents.

FIEMAP uses `ext4_fiemap()` for normal and xattr reporting and `ext4_get_es_cache()` to report the in-memory extent status cache. `ext4_ext_precache()` walks the whole on-disk tree and populates ES cache entries when `FIEMAP_FLAG_CACHE` requests it.

Fast-commit replay helpers bypass normal journal handles in places. `ext4_ext_replay_update_ex()` splits as needed and patches physical block and unwritten state. `ext4_ext_replay_shrink_inode()` tries to merge replay-created extents. `ext4_ext_replay_set_iblocks()` recomputes `i_blocks`, and `ext4_ext_clear_bb()` marks blocks used during replay recovery.

## Dependencies

This file depends on Linux VFS, buffer heads, journaling, quota, page cache, fiemap, iomap, scheduler memory flags, ext4 journaling helpers, extent definitions, xattr support, KUnit static stubs, and ext4 tracepoints.

Key internal dependencies include:

- `ext4_journal_*`, `ext4_mark_inode_dirty()`, and `__ext4_handle_dirty_metadata()` for transactional metadata updates.
- `ext4_mb_new_blocks()`, `ext4_new_meta_blocks()`, and `ext4_free_blocks()` for data and metadata allocation.
- `ext4_es_cache_extent()`, `ext4_es_insert_extent()`, `ext4_es_remove_extent()`, `ext4_es_find_extent_range()`, `ext4_is_pending()`, and `ext4_remove_pending()` for extent status cache and pending reservation coordination.
- `ext4_issue_zeroout()`, `ext4_block_zero_eof()`, and `ext4_zero_partial_blocks()` for zeroing paths.
- `iomap_fiemap()` and `ext4_iomap_report_ops` for user-visible extent reporting.
- Locking primitives around `EXT4_I(inode)->i_data_sem`, `inode_lock()`, `filemap_invalidate_lock()`, `inode_dio_wait()`, and page-cache writeback helpers.

## Integration Points

- `ext4_map_blocks()` calls into `ext4_ext_map_blocks()` for extent-mapped inodes. This is the central integration point with buffered I/O, direct I/O, writeback, fallocate, and replay paths.
- The extent status cache is updated whenever persistent mapping knowledge changes or lookup discovers holes. The code avoids caching in sensitive conversion paths with `EXT4_EX_NOCACHE` when callers do not hold the broader locks needed to keep ES state stable.
- Fallocate operations integrate with VFS flags and ext4 inode size/disksize updates. Collapse and insert range explicitly mark fast commit ineligible for range operations.
- Bigalloc integration appears throughout allocation and removal. Logical block to cluster conversions shape allocation sizes, implied cluster reuse, pending reservations, and reserved cluster reaccounting.
- Metadata checksum and `buffer_verified` state integrate with block reads and journal dirtying: verification is cleared before write access and restored after successful dirtying.
- KUnit static stubs and exported symbols allow test code to replace or exercise selected internal paths.

## Risks

- Extent tree corruption risk is high if parent indexes are not corrected after changing the first extent in a leaf. The file has explicit correction paths and cleanup that clears `buffer_verified` after partial failures.
- Journal credit estimation and transaction restart are fragile. `ext4_datasem_ensure_credits()` may drop and reacquire `i_data_sem`, so callers must be written to tolerate restart and path revalidation.
- Split failure fallback is complex. ENOSPC, EDQUOT, and ENOMEM can trigger zeroout or state restoration paths; stale ES cache entries are removed after failed splits.
- Bigalloc partial cluster handling is easy to get wrong. `partial_cluster`, pending reservations, and rereservation logic must prevent freeing clusters shared by remaining extents or delayed/unwritten blocks.
- Unwritten extent conversion has several fast and fallback paths. Incorrect length, physical contiguity, or zeroout decisions can expose stale data or misreport initialized blocks.
- Range shifting for collapse/insert mutates many logical block numbers and parent indexes. It depends on alignment, page-cache invalidation, and sufficient journal credits.
- Several replay helpers operate with `handle == NULL` and have special locking/dirtying behavior; normal assumptions about journaling do not always hold.
- The file still contains `BUG_ON()` and comments noting places where errors should be converted to recoverable corruption handling.

## Test and Build Signals

- Compile-time coverage includes normal ext4 builds plus conditional blocks for `AGGRESSIVE_TEST`, `CHECK_BINSEARCH`, `EXTENTS_STATS`, and `CONFIG_EXT4_KUNIT_TESTS`.
- KUnit-facing exports provide direct signals for extent dirtying, zeroout, ES shrinker registration, ES tree operations, block mapping, extent insertion, and extent lookup.
- Runtime diagnostics include `trace_ext4_*` tracepoints for mapping, insertion, removal, shrink/cache interaction, fallocate, and replay-related behavior.
- Integrity signals include metadata checksum verification, `EXT4_ERROR_INODE()` reports, `ext4_error_inode_err()`, warnings on unexpected mappings, and `ext4_std_error()` journal error propagation.
- User-visible behavior can be exercised through truncate, punch hole, collapse range, insert range, zero range, write zeroes, fallocate preallocation, direct-I/O unwritten conversion, fiemap, and fast-commit replay recovery.
