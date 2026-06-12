# Research: sources/linux/fs/xfs/libxfs/xfs_btree_mem.h

## Purpose
`xfs_btree_mem.h` declares the address model, state container, and public hooks for XFS in-memory btrees backed by memory buffer targets. It lets the generic btree layer treat xfile block numbers as long-format btree pointers while keeping the memory-backend API behind `CONFIG_XFS_BTREE_IN_MEM`.

## Important APIs and Data Structures
- `typedef uint64_t xfbno_t` defines the in-memory btree block number type.
- `XFBNO_BLOCKSIZE`, `XFBNO_BBSHIFT`, and `XFBNO_BBSIZE` map xfile block sizing to basic-block units.
- `xfbno_to_daddr` and `xfs_daddr_to_xfbno` convert between xfile block numbers and XFS disk-address units.
- `struct xfbtree` stores the buffer target, highest allocated block number, owner, root pointer, level count, and two-entry max/min record arrays for leaf and node levels.
- `xfbtree_verify_bno` verifies a block number against the memory buffer target when in-memory btrees are enabled.
- Declarations expose root, pointer, cursor, geometry, allocation, initialization/destruction, and transaction commit/cancel functions implemented in `xfs_btree_mem.c`.

## Control Flow
- Callers initialize a `struct xfbtree` through `xfbtree_init`, then create cursors whose `bc_mem.xfbtree` points at it.
- Generic btree callbacks use `xfbtree_set_root`, `xfbtree_init_ptr_from_cur`, `xfbtree_alloc_block`, `xfbtree_free_block`, `xfbtree_get_minrecs`, and `xfbtree_get_maxrecs`.
- Transaction users call `xfbtree_trans_commit` to flush and detach buffers or `xfbtree_trans_cancel` to detach buffers before discarding the ephemeral tree.
- With `CONFIG_XFS_BTREE_IN_MEM` disabled, only `xfbtree_verify_bno(...)` remains and always returns false, preventing accidental pointer validation success.

## Dependencies
- Depends on `XMBUF_BLOCKSIZE`, `XMBUF_BLOCKSHIFT`, `BBSHIFT`, `xmbuf_verify_daddr`, and XFS address types.
- Uses generic `union xfs_btree_ptr`, `struct xfs_btree_cur`, `struct xfs_buf`, `struct xfs_mount`, `struct xfs_trans`, and `struct xfs_buftarg`.
- Assumes the including compilation unit has the core XFS and btree type definitions available.

## Integration Points
- `xfs_btree.c` uses conversion helpers and `xfbtree_verify_bno` for memory btree pointer validation, address translation, and readahead.
- `xfs_btree_mem.c` implements the declared backend functions.
- Concrete in-memory btree operation vectors can use the declared functions directly as `struct xfs_btree_ops` callbacks.
- Online repair code can store temporary btree state in `struct xfbtree` and manage buffer transaction boundaries with the transaction helpers.

## Risks
- `struct xfbtree` has only two geometry slots, selected by `level != 0`; callers needing more varied per-level geometry must fit the generic leaf/node model.
- The disabled-config fallback validates no block numbers; code must not assume in-memory btree functionality exists unless the config is enabled.
- The address conversion helpers are simple shifts; incorrect block-size constants would corrupt address translation across the memory btree layer.
- `owner` is caller-managed during initialization according to comments in the implementation, so missing owner setup can lead to incorrect formatted block ownership.

## Test and Build Signals
- Build configuration is the primary signal: `CONFIG_XFS_BTREE_IN_MEM` controls whether real APIs are declared.
- Inline conversion helpers provide deterministic test points for round-tripping `xfbno_t` to `xfs_daddr_t`.
- `xfbtree_verify_bno` gives a direct validation hook for boundary tests against an xfile buffer target.
