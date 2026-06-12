# Research: sources/linux/fs/xfs/libxfs/xfs_btree.h

## Purpose
`xfs_btree.h` is the public interface and central contract for the generic XFS btree layer. It defines the opaque on-disk key, pointer, and record unions, the btree operation vector, cursor layout, feature flags, query callbacks, traversal flags, and exported helper prototypes used by concrete btree implementations and support code.

## Important APIs and Data Structures
- `union xfs_btree_ptr`, `union xfs_btree_key`, and `union xfs_btree_rec` wrap short/long pointers and all supported btree-specific key/record formats.
- `enum xbtree_key_contig` and `xbtree_key_contig()` classify key fields as gap, contiguous, or overlapping.
- `enum xfs_btree_type` distinguishes AG-rooted, inode-rooted, and in-memory btrees.
- `struct xfs_btree_ops` is the core polymorphic interface. It carries names, type, geometry flags, structure sizes, buffer ops, stats offsets, sick masks, cursor duplication/update hooks, root setters, allocation/free callbacks, min/max record functions, key/record conversion, comparisons, order checks, contiguity checks, and inode-root reallocation.
- `union xfs_btree_irec` is the in-core record container used by cursor search and insert paths.
- `struct xfs_btree_level` stores per-level buffer, one-based pointer index, and readahead state.
- `struct xfs_btree_cur` stores transaction, mount, ops, flags, current in-core record, tree height, group, type-specific root context, per-format private counters, and flexible-array level state.
- Exported APIs cover block checking, cursor duplication/deletion, block initialization, lookup/movement/update/insert/delete, record fetch, owner changes, CRCs, block logging, address helpers, range queries, block visitation/counting, cursor-cache lifecycle, and metafile allocation/freeing.

## Control Flow
- Users create a cursor with type-specific code that ultimately uses `xfs_btree_alloc_cursor`, populates AG/inode/memory context, and installs concrete `xfs_btree_ops`.
- Generic operations call through `bc_ops` to translate between in-core records and disk records/keys, compare keys, set roots, allocate or free blocks, and compute geometry.
- Cursor state flows through `bc_levels[]`: each level has a currently held block buffer and one-based index. The root can be a real buffer, an inode fork block, or a fake staging root depending on cursor type and flags.
- Range scans use `xfs_btree_query_range_fn` callbacks and are controlled by the return value from the callback, including `-ECANCELED` as a deliberate stop signal.
- Block visitation uses `xfs_btree_visit_blocks_fn` plus flags that select record blocks, leaf blocks, or all blocks.

## Dependencies
- Forward declarations cover XFS buffer, inode, mount, transaction, ifork, and per-AG/group types.
- The key, record, and in-core record unions depend on concrete XFS btree formats such as bmap, alloc, inode allocation, rmap, and refcount structures that must be included before or alongside this header in real builds.
- The header assumes XFS endian types, kernel helpers such as `struct_size_t`, `kmem_cache_zalloc`, `ASSERT`, and XFS constants like `NULLFSBLOCK`, `NULLAGBLOCK`, and `XFS_BTREE_*_LEN`.
- In-memory declarations depend on `struct xfbtree` from `xfs_btree_mem.h` through forward-compatible cursor fields.

## Integration Points
- Concrete btree files provide `xfs_btree_ops` instances and call exported generic helpers from `xfs_btree.c`.
- Staging code uses `XFS_BTREE_STAGING`, fake-root fields in `bc_ag` and `bc_ino`, and `xfs_btree_at_iroot`.
- In-memory btree code uses `XFS_BTREE_TYPE_MEM`, the `bc_mem.xfbtree` cursor arm, and the generic long-pointer helpers.
- Buffer verifier implementations use the CRC and verify prototypes declared here.
- Higher-level repair, scrub, allocation, and mapping code can use query, visit, count, and ownership APIs without knowing concrete block layouts.

## Risks
- `struct xfs_btree_ops` is a wide contract; missing or inconsistent callbacks can break generic algorithms far from the concrete btree implementation.
- `bc_levels[]` must remain last in `struct xfs_btree_cur`; `xfs_btree_cur_sizeof()` depends on the flexible-array layout.
- The unions reserve storage for multiple btree formats; direct access to private big-key storage is explicitly discouraged.
- Geometry flags change algorithmic behavior, especially overlapping interval keys and inode roots that can store records.
- Pointer length must match btree type and block format; many helpers branch on `ptr_len` and assume correct endian width.

## Test and Build Signals
- Compile-time signals include function prototype consistency with `xfs_btree.c`, concrete btree files, staging, and in-memory btree code.
- Runtime assertions in inline helpers check pointer length and inode-root conditions.
- Public flags and return contracts provide expected test surfaces: lookup status values, visit flags, query callback cancellation with `-ECANCELED`, and record-packing outcomes from `xfs_btree_has_records`.
- The header does not define standalone tests, but it exposes deterministic helpers such as `xbtree_key_contig`, `xfs_btree_get_numrecs`, `xfs_btree_set_numrecs`, and key comparison wrappers suitable for focused validation.
