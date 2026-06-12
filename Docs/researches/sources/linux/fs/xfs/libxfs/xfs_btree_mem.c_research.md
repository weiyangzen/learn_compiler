# Research: sources/linux/fs/xfs/libxfs/xfs_btree_mem.c

## Purpose
`xfs_btree_mem.c` adapts the generic btree engine to ephemeral in-memory btrees backed by an XFS memory buffer target/xfile. These btrees are used by online repair-style workflows that build temporary btrees in memory and later stage or discard them without committing their buffers through the normal filesystem log.

## Important APIs and Data Structures
- `xfbtree_set_root` updates the in-memory root pointer and level count from the generic `set_root` callback.
- `xfbtree_init_ptr_from_cur` initializes a generic btree pointer from `xfbtree->root`.
- `xfbtree_dup_cursor` duplicates a memory btree cursor, preserving flags, height, group reference, and the shared `struct xfbtree`.
- `xfbtree_init` initializes `struct xfbtree` geometry, root state, and an empty leaf root block in the supplied buffer target.
- `xfbtree_alloc_block` allocates monotonically increasing xfile block numbers and returns them as long btree pointers.
- `xfbtree_free_block` shrinks `highest_bno` only when the last allocated block is freed.
- `xfbtree_get_minrecs` and `xfbtree_get_maxrecs` return leaf or node geometry from `xfbtree`.
- `xfbtree_trans_commit` writes dirty xfbtree buffers immediately to the backing xfile and detaches them from the transaction.
- `xfbtree_trans_cancel` detaches xfbtree buffers from the transaction without undoing in-memory changes.

## Control Flow
- Initialization requires CRC-enabled mounts and long-format pointers. `xfbtree_init` zeroes the structure, stores the target, computes leaf/node min and max records from `XMBUF_BLOCKSIZE`, initializes `highest_bno` and `nlevels`, and calls `xfbtree_init_leaf_block`.
- Root leaf creation allocates block zero via `xfs_buf_get`, assigns btree buffer ops, formats the block with `xfs_btree_init_buf`, releases the buffer, and records the root pointer.
- Block allocation increments `highest_bno`, verifies the resulting xfile address against the backing target, returns `stat = 0` if out of range, and otherwise stores the block number in `new->l`.
- Transaction commit walks `tp->t_items`, matches buffer log items whose target is the xfbtree target, detaches each matched buffer from the transaction, finalizes dirty data via `xmbuf_finalize`, releases buffers, and recomputes the transaction dirty flag from non-xfbtree log items.
- Transaction cancel follows the same matching and detaching loop but skips finalization; callers are told by comments not to access the btree afterwards because changes are not rolled back.

## Dependencies
- Depends on generic btree declarations from `xfs_btree.h` and memory-btree declarations from `xfs_btree_mem.h`.
- Uses xfile/memory buffer helpers from `xfs_buf_mem.h`, including address verification, transaction buffer detachment, buffer target draining, and finalization.
- Uses XFS transaction and buffer-log item structures to find and detach ephemeral buffers from transaction item lists.
- Uses `xfs_btree_init_buf`, `xfs_btree_alloc_cursor`, and generic cursor fields from the core btree implementation.
- Tracepoints provide runtime instrumentation for root creation, initialization, allocation, freeing, commit, and cancel.

## Integration Points
- Concrete in-memory btree ops should set `type = XFS_BTREE_TYPE_MEM`, use long pointers, provide CRC-capable buffer ops, and wire root, pointer, cursor duplication, allocation, free, and geometry callbacks to these functions.
- Generic `xfs_btree.c` calls `xfbtree_verify_bno` for memory pointer validation and uses xfile block-to-daddr conversions for buffer reads and readahead.
- Staging and online repair code can build a temporary xfbtree, commit its buffers to the backing xfile with `xfbtree_trans_commit`, and later destroy the target with `xfbtree_destroy`.

## Risks
- The code assumes exclusive synchronization around commit because buffer locks are dropped between delayed-write queuing and submit/finalization.
- `xfbtree_trans_cancel` does not revert changes; using the btree after cancel risks reading a partially detached or inconsistent structure.
- Allocation is monotonic and free only reclaims the current high-water block, so non-LIFO frees do not reduce `highest_bno`.
- Initialization rejects non-CRC mounts and non-long-pointer btrees; callers must enforce compatible ops before using the memory backend.
- Transaction dirty-flag reconstruction must correctly preserve dirty non-xfbtree items or normal transaction semantics would be affected.

## Test and Build Signals
- Code is guarded by declarations under `CONFIG_XFS_BTREE_IN_MEM` in the header; builds without that config expose only a false `xfbtree_verify_bno` macro.
- Assertions check that cursors passed to most APIs have `bc_ops->type == XFS_BTREE_TYPE_MEM`.
- Error paths from `xfs_buf_get`, initialization, out-of-range block verification, and `xmbuf_finalize` are propagated to callers.
- Runtime tracepoints are present for allocation/free and transaction commit/cancel events.
