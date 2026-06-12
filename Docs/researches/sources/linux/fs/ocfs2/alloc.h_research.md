# Research: sources/linux/fs/ocfs2/alloc.h

## Purpose

`alloc.h` declares the public allocation, extent-btree, truncate-log, deferred-deallocation, truncate, path, and trim interfaces implemented by `alloc.c`. It also exposes the generic `ocfs2_extent_tree` abstraction so other OCFS2 components can use the same btree code for file data, xattr trees, xattr value storage, indexed-directory roots, and refcount metadata.

The header is the contract boundary for callers: it defines what context must be initialized, how callers request tree mutations, how they pass allocation and deallocation state, and which helper structures are safe to manipulate outside `alloc.c`.

## Important APIs/Data Structures

- `OCFS2_MAX_XATTR_TREE_LEAF_SIZE`: caps xattr tree leaf extents at 64 KiB.
- `struct ocfs2_extent_tree`: generic btree root descriptor with operation table pointer, root buffer, root extent list, caching info, root journal accessor, opaque backing object, max leaf clusters, and optional cached-deallocation context.
- `ocfs2_init_dinode_extent_tree()`, `ocfs2_init_xattr_tree_extent_tree()`, `ocfs2_init_xattr_value_extent_tree()`, `ocfs2_init_dx_root_extent_tree()`, `ocfs2_init_refcount_extent_tree()`: type-specific extent-tree initializers.
- `ocfs2_read_extent_block()`: cached extent-block read with validation.
- Extent mutation APIs: `ocfs2_insert_extent()`, `ocfs2_add_clusters_in_btree()`, `ocfs2_split_extent()`, `ocfs2_mark_extent_written()`, `ocfs2_change_extent_flag()`, `ocfs2_remove_extent()`, `ocfs2_remove_btree_range()`, and `ocfs2_num_free_extents()`.
- `enum ocfs2_alloc_restarted`: restart reason for allocation insertion, distinguishing no restart, transaction restart, and metadata reservation restart.
- `ocfs2_extend_meta_needed()`: conservative metadata block estimate for one tree depth shift plus new leaf/top-level blocks.
- Inline/truncate APIs: `ocfs2_dinode_new_extent_list()`, `ocfs2_set_inode_data_inline()`, `ocfs2_convert_inline_data_to_extents()`, `ocfs2_zero_range_for_truncate()`, `ocfs2_commit_truncate()`, and `ocfs2_truncate_inline()`.
- Truncate-log APIs: initialization, shutdown, scheduled flushing, explicit flushing, recovery begin/complete, capacity check, append, low-level flush, and opportunistic free-space recovery.
- `struct ocfs2_cached_dealloc_ctxt`: caller-visible deferred deallocation state for suballocator blocks and global clusters.
- `struct ocfs2_truncate_context`: truncate helper state containing dealloc context, allocator lock state, and the last extent-block buffer.
- Path APIs and macros: `struct ocfs2_path_item`, `struct ocfs2_path`, `OCFS2_MAX_PATH_DEPTH`, `path_*` accessors, and helpers for path allocation, reinitialization, journaling, path lookup, neighbor-leaf lookup, and subtree-root detection.
- `ocfs2_rec_clusters()` and `ocfs2_is_empty_extent()`: inline helpers for interpreting extent records.
- `ocfs2_map_and_dirty_folio()` and `ocfs2_trim_fs()`: public page-cache zeroing/mapping and filesystem trim helpers.

## Control Flow

Typical callers first initialize a `struct ocfs2_extent_tree` using the initializer matching the on-disk root object. They then pass that tree to read/query helpers, allocation insertion, split/flag mutation, or removal routines. The header requires the caller to provide journal handles, metadata/data allocation contexts, and cached deallocation contexts where needed rather than hiding transaction lifetime.

Allocation flow exposed by the header is `ocfs2_add_clusters_in_btree()` for callers that want clusters claimed and inserted together, or `ocfs2_insert_extent()` for callers that already have a physical block range. `ocfs2_add_clusters_in_btree()` reports restart causes through `enum ocfs2_alloc_restarted`, allowing higher layers to restart with more metadata or a fresh transaction.

Extent modification flow is range based. Callers locate or prepare a path, then use `ocfs2_split_extent()` for a precise record rewrite, `ocfs2_change_extent_flag()` or `ocfs2_mark_extent_written()` for flag transitions, and `ocfs2_remove_extent()`/`ocfs2_remove_btree_range()` for deletion. `ocfs2_remove_btree_range()` is the higher-level interface that also integrates physical-cluster freeing, refcount handling, and truncate-log behavior.

Truncate flow is split between pre-zeroing and metadata removal. `ocfs2_zero_range_for_truncate()` protects partial clusters, `ocfs2_commit_truncate()` removes extent records beyond the new file size, and `ocfs2_truncate_inline()` handles inline-data files.

Deferred deallocation flow starts with `ocfs2_init_dealloc_ctxt()`, accumulates block or cluster frees through `ocfs2_cache_block_dealloc()` and `ocfs2_cache_cluster_dealloc()`, optionally checks cluster presence with `ocfs2_dealloc_has_cluster()`, and later drains all cached frees with `ocfs2_run_deallocs()`.

Path flow starts from `ocfs2_new_path_from_et()` or `ocfs2_new_path_from_path()`, then `ocfs2_find_path()` populates interior nodes. Mutation code journals paths with `ocfs2_path_bh_journal_access()` or `ocfs2_journal_access_path()`, uses neighbor helpers to find adjacent leaves, and frees/reinitializes paths with `ocfs2_free_path()` or `ocfs2_reinit_path()`.

## Dependencies

The header refers to OCFS2 on-disk structures (`ocfs2_dinode`, `ocfs2_extent_list`, `ocfs2_extent_rec`), runtime structures (`ocfs2_super`, `ocfs2_caching_info`, `ocfs2_xattr_value_buf`, `ocfs2_alloc_context`, `ocfs2_cached_dealloc_ctxt`, `ocfs2_path`), Linux VFS structures (`inode`, `super_block`, `buffer_head`, `folio`, `fstrim_range`), and journal handles (`handle_t`).

Because this is an internal OCFS2 header, it assumes surrounding OCFS2 headers provide definitions for cluster/block conversion helpers, journal access function types, allocation contexts, xattr/refcount structures, and truncate-log constants.

## Integration Points

- File allocation and write paths consume the btree insertion and unwritten-extent APIs.
- Truncate and hole-punch paths consume the zeroing, remove-range, truncate-commit, truncate-log, and deferred-dealloc APIs.
- Xattr, indexed-directory, and refcount code integrate by initializing the appropriate extent tree and then using generic btree mutation helpers.
- Recovery and mount lifecycle code integrate with truncate-log initialization, shutdown, begin recovery, and complete recovery APIs.
- Suballocator code integrates through `ocfs2_cache_block_dealloc()`, `ocfs2_cache_cluster_dealloc()`, and `ocfs2_run_deallocs()`.
- Fstrim/VFS integration reaches OCFS2 allocation state through `ocfs2_trim_fs()`.

## Risks

- `struct ocfs2_extent_tree` exposes internal root pointers and callback-derived state. Callers must initialize it with the correct helper for the backing object or root journaling and cluster accounting will target the wrong metadata.
- `ocfs2_extend_meta_needed()` is intentionally conservative. Callers that under-reserve metadata can hit restart paths or fail mutations; callers that misunderstand the root extent-list requirement can get an invalid estimate.
- `ocfs2_rec_clusters()` interprets the same on-disk record differently for interior versus leaf lists. Passing a record with the wrong list context corrupts range calculations.
- `ocfs2_is_empty_extent()` is valid only for leaf nodes. Using it on interior records would misread `e_int_clusters` layout as leaf state.
- `OCFS2_MAX_PATH_DEPTH` is fixed at 5. Corrupt or unsupported tree depths must be rejected before path arrays are indexed.
- Cached deallocation contexts are not self-draining. Callers must run `ocfs2_run_deallocs()` after mutation paths that may cache frees.
- Many APIs require caller-held locks and active journal handles, but those preconditions are documented mostly by implementation comments and calling convention rather than encoded in types.

## Test/Build Signals

- Header/API build coverage should compile all OCFS2 objects that include `alloc.h`, catching signature drift for extent-tree initializers, mutation APIs, and path helpers.
- Unit-style coverage is most valuable for inline helpers: `ocfs2_rec_clusters()` with interior and leaf extent lists, `ocfs2_is_empty_extent()` on leaf records, and `ocfs2_extend_meta_needed()` across tree depths.
- Integration tests should exercise each exported initializer by mutating dinode, xattr, dx-root, and refcount extent trees.
- Truncate and deallocation tests should verify callers initialize and drain `ocfs2_cached_dealloc_ctxt` and that truncate-log flush/recovery APIs preserve cluster accounting.
- Path helper tests should cover leftmost/rightmost leaf neighbor discovery and subtree-root detection in multi-level trees.
- Trim tests should enter through `ocfs2_trim_fs()` and validate returned `range->len` for partial and complete bitmap ranges.
