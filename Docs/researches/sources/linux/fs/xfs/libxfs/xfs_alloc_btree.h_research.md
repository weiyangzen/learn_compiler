# Research: sources/linux/fs/xfs/libxfs/xfs_alloc_btree.h

## Purpose
`xfs_alloc_btree.h` declares the free-space btree block layout helpers and public entry points for bnobt/cntbt cursor creation, sizing, staged commit, maximum height computation, and cursor-cache lifecycle.

## Important APIs/data structures
- `XFS_ALLOC_BLOCK_LEN(mp)` selects the short btree block header length based on CRC support.
- `XFS_ALLOC_REC_ADDR`, `XFS_ALLOC_KEY_ADDR`, and `XFS_ALLOC_PTR_ADDR` compute record, key, and pointer addresses inside allocation btree blocks.
- `xfs_bnobt_init_cursor` and `xfs_cntbt_init_cursor` create btree cursors for the by-block and by-count trees.
- `xfs_allocbt_maxrecs`, `xfs_allocbt_calc_size`, and `xfs_allocbt_maxlevels_ondisk` expose sizing logic.
- `xfs_allocbt_commit_staged_btree` installs rebuilt free-space btrees.
- `xfs_allocbt_init_cur_cache` and `xfs_allocbt_destroy_cur_cache` manage the cursor slab cache.

## Control flow
The header-level address macros are used by btree code and userspace/libxfs-style code to interpret on-disk btree blocks after accounting for CRC header differences. Runtime control enters through cursor constructors and staged commit declarations, with the implementation in `xfs_alloc_btree.c` providing the actual btree operation callbacks.

## Dependencies
The header forward-declares buffers, btree cursors, mounts, perag state, and fake-root staging state. It depends on allocation btree record/key/pointer typedefs and generic btree constants from surrounding XFS format and btree headers included by consumers.

## Integration points
Allocation code includes this header for bnobt/cntbt cursor constructors and record address macros. AG initialization uses the ops declared by the implementation and the record address macro to seed new free-space btree roots. Online repair uses staged commit support after rebuilding free-space btrees.

## Risks
The pointer arithmetic macros must match the exact on-disk layout for CRC and non-CRC filesystems. Any mismatch corrupts record/key/pointer interpretation. Cursor cache sizing depends on the maximum on-disk height; if it is too small, large filesystems or repair paths can overrun assumptions. Userspace consumers noted by comments may depend on macros that appear unused in-kernel.

## Test/build signals
Build tests should compile both kernel and libxfs consumers with CRC and non-CRC format support. Runtime signals include correct btree traversal on filesystems with different block sizes, max-record calculations matching mkfs/repair expectations, and staged btree commits during online repair.
