# Research: sources/linux/fs/xfs/libxfs/xfs_btree.c

## Purpose
`xfs_btree.c` is the generic XFS btree engine. It implements shared cursor navigation, lookup, insert, delete, update, block verification, buffer access, record/key/pointer movement, owner updates, range queries, geometry helpers, and cursor-cache lifecycle for concrete btree types supplied through `struct xfs_btree_ops`. The file supports AG-rooted short-pointer btrees, inode-rooted long-pointer btrees, and xfile-backed in-memory btrees through type-dispatched helpers.

## Important APIs and Data Structures
- `xfs_btree_magic` selects the disk magic from `ops->buf_ops->magic[]` according to CRC support.
- `xfs_btree_check_block`, `__xfs_btree_check_block`, and `__xfs_btree_check_ptr` validate block headers, sibling pointers, record counts, levels, owners, and pointer ranges for AG, inode, and in-memory trees.
- CRC helpers `xfs_btree_fsblock_calc_crc`, `xfs_btree_fsblock_verify_crc`, `xfs_btree_agblock_calc_crc`, and `xfs_btree_agblock_verify_crc` integrate btree blocks with XFS buffer checksums and log sequence numbers.
- Cursor lifecycle and movement APIs include `xfs_btree_dup_cursor`, `xfs_btree_del_cursor`, `xfs_btree_increment`, `xfs_btree_decrement`, and `xfs_btree_goto_left_edge`.
- Core mutation APIs include `xfs_btree_lookup`, `xfs_btree_update`, `xfs_btree_insert`, `xfs_btree_delete`, `xfs_btree_new_iroot`, and the private split/shift/join/root promotion helpers behind them.
- Addressing helpers `xfs_btree_rec_addr`, `xfs_btree_key_addr`, `xfs_btree_high_key_addr`, and `xfs_btree_ptr_addr` compute one-based positions inside btree blocks using sizes from `bc_ops`.
- Traversal and inspection APIs include `xfs_btree_query_range`, `xfs_btree_query_all`, `xfs_btree_visit_blocks`, `xfs_btree_count_blocks`, `xfs_btree_has_records`, and `xfs_btree_has_more_records`.
- `xfs_btree_alloc_metafile_block` and `xfs_btree_free_metafile_block` provide allocation hooks for inode-rooted metadata btrees.

## Control Flow
- Block validation starts in `xfs_btree_check_block`, dispatches by `bc_ops->type`, reports corruption through `XFS_IS_CORRUPT`/errtags, marks the btree sick, and returns `-EFSCORRUPTED` on failure.
- Lookup initializes a root pointer with `xfs_btree_init_ptr_from_cur`, descends from root to leaf via `xfs_btree_lookup_get_block`, performs per-block binary search with `cmp_key_with_cur`, records cursor positions per level, and adjusts final leaf position for EQ/LE/GE semantics.
- Increment/decrement first try to move within the current block, then walk up until a parent entry can move, then walk back down to the opposite edge of child blocks while replacing cursor buffers.
- Update replaces the current leaf record, logs the record span, and propagates key changes upward when the updated entry can affect parent low/high keys.
- Insert constructs a record and key from `bc_rec`, calls `xfs_btree_insrec` from leaf upward, shifts entries when room exists, uses `xfs_btree_make_block_unfull` to shift to siblings or split full blocks, and may allocate a new root. Multi-level splits can switch to temporary duplicated cursors.
- Delete calls `xfs_btree_delrec` from leaf upward while joins require parent deletion. The deletion path shifts entries out, shrinks record counts, tries root contraction, rebalances with sibling shifts, joins underfull blocks, frees removed blocks, and forces overlapped high-key repair after joins.
- Range queries choose a simple ordered scan for non-overlapping btrees and a depth-first interval-tree walk for overlapping btrees. The overlapped walker descends only into child key ranges that can intersect the query range and releases node buffers if no leaf record remains pinned.
- Owner change traverses all blocks with `xfs_btree_visit_blocks`, edits v5 owner fields, and either logs ordered buffers in a transaction or queues delayed-write buffers outside a transaction.

## Dependencies
- Includes many XFS libxfs subsystems: mount, inode, transaction, buffer items, allocation, health, staging, in-memory btrees, rmap, quota, metadir/metafile, and concrete btree headers.
- Relies heavily on `struct xfs_btree_ops` callbacks from `xfs_btree.h` for geometry, comparisons, key/record conversion, root updates, block allocation/freeing, and inode-root reallocation.
- Uses buffer and transaction primitives such as `xfs_trans_read_buf`, `xfs_trans_get_buf`, `xfs_trans_log_buf`, `xfs_trans_brelse`, `xfs_trans_binval`, `xfs_buf_readahead`, and delayed-write buffer lists.
- Uses verification helpers from the surrounding XFS code, including `xfs_verify_fsbno`, `xfs_verify_agbno`, `xmbuf_verify_daddr`, `xfs_log_check_lsn`, and UUID checks.
- Uses `xfs_btree_mem.h` conversions for in-memory btree addresses and `xfs_btree_staging.h` state for staging cursors.

## Integration Points
- Concrete btrees integrate by filling `struct xfs_btree_ops`; this file provides the generic behavior and calls back for type-specific records, keys, pointers, root handling, and block allocation.
- Buffer verifiers in concrete btree code can call exported verify helpers such as `xfs_btree_fsblock_verify`, `xfs_btree_agblock_verify`, and `xfs_btree_memblock_verify`.
- Staging cursors interact through `XFS_BTREE_STAGING`, fake-root-aware `xfs_btree_init_ptr_from_cur`, and guarded mutation paths that reject normal block allocation/freeing for staging cursors.
- In-memory btrees integrate through `XFS_BTREE_TYPE_MEM`, `xfbtree_verify_bno`, xfile-backed buffer targets, and long-pointer block verification.
- Online repair and metadata conversion code can use `xfs_btree_visit_blocks`, `xfs_btree_change_owner`, range queries, block counts, and metafile allocation hooks.

## Risks
- Cursor state is delicate: level pointers, buffer pins, and temporary duplicated cursors must stay synchronized across splits, joins, root changes, and error exits.
- Btree block indexes are one-based; off-by-one mistakes in record/key/pointer address arithmetic can corrupt metadata.
- Overlapping btrees require high-key propagation even when the low key is unchanged; missed updates can make interval queries skip live records.
- Staging cursors intentionally reject normal modification allocation/free paths; callers that mix bulk-load and regular operations can trigger corruption assertions.
- Inode-rooted trees have special root-in-fork behavior with no buffer pointer, different max-record geometry, and root promotion/demotion paths that require careful memory reallocation.
- Verification depends on correctly matching pointer width, owner, block address, UUID, and CRC state; any mismatch is treated as metadata corruption.

## Test and Build Signals
- The file is compiled only in an XFS/libxfs environment with all included headers and concrete btree providers available.
- `#ifdef DEBUG` blocks add pointer, block, and ordering assertions around lookup, movement, split, shift, and delete paths.
- `#ifdef __KERNEL__` enables the worker-thread split path for bmap btree stack pressure; non-kernel builds map `xfs_btree_split` directly to `__xfs_btree_split`.
- Runtime corruption signals include `-EFSCORRUPTED`, `xfs_btree_mark_sick`, `xfs_buf_mark_corrupt`, `XFS_CORRUPTION_ERROR`, and tracepoints throughout lookup, allocation, split, bulk movement, and owner changes.
- Geometry helper outputs from `xfs_btree_compute_maxlevels`, `xfs_btree_calc_size`, and `xfs_btree_space_to_height` are deterministic signals useful for unit-style validation of btree sizing.
