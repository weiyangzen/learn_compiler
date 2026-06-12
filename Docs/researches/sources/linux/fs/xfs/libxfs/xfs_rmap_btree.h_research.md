# Research: sources/linux/fs/xfs/libxfs/xfs_rmap_btree.h

## Purpose
`xfs_rmap_btree.h` declares the on-disk layout accessors and management APIs for the per-AG reverse mapping btree, including staged commits and optional in-memory rmap btree constructors.

## Important APIs and Data Structures
- `XFS_RMAP_BLOCK_LEN` defines the v5 short-form btree header size for rmap blocks.
- `XFS_RMAP_REC_ADDR`, `XFS_RMAP_KEY_ADDR`, `XFS_RMAP_HIGH_KEY_ADDR`, and `XFS_RMAP_PTR_ADDR` compute leaf records, low keys, high keys, and pointers inside an overlapping btree block.
- Public APIs include `xfs_rmapbt_init_cursor`, `xfs_rmapbt_commit_staged_btree`, `xfs_rmapbt_maxrecs`, `xfs_rmapbt_compute_maxlevels`, `xfs_rmapbt_calc_size`, `xfs_rmapbt_max_size`, `xfs_rmapbt_calc_reserves`, `xfs_rmapbt_maxlevels_ondisk`, cursor-cache lifecycle functions, `xfs_rmapbt_mem_cursor`, and `xfs_rmapbt_mem_init`.

## Control Flow
Runtime code creates a cursor with `xfs_rmapbt_init_cursor` and then uses generic btree APIs. Geometry setup computes maxlevels before normal operation. Rebuild code can create staged or in-memory trees and later commit a staged root through `xfs_rmapbt_commit_staged_btree`.

## Dependencies
The header forward-declares buffers, btree cursors, mounts, staged fake roots, and in-memory btree containers. Its address macros depend on on-disk rmap record, key, and pointer structures from the XFS format layer.

## Integration Points
The header is consumed by reverse-map update code, AG reservation setup, online repair/rebuild code, and userspace libxfs consumers that need stable on-disk layout macros. The high-key accessor is specific to overlapping btree geometry.

## Risks
Because rmap btrees are overlapping, key and pointer layout uses two keys per pointer; address calculations must stay synchronized with btree geometry. In-memory cursor APIs are only meaningful when the corresponding build configuration supplies the implementation.

## Test and Build Signals
Compile-time coverage should verify declarations against both normal and in-memory btree implementations. Runtime signals include successful cursor allocation, correct max-record calculations for leaf/internal nodes, correct staged-tree AGF updates, and in-memory tree initialization when configured.
