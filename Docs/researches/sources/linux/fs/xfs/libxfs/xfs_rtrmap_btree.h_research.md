# Research: sources/linux/fs/xfs/libxfs/xfs_rtrmap_btree.h

## Purpose
This header exposes the realtime reverse-mapping btree API and its incore/ondisk inode-root layout helpers. It defines the address arithmetic needed for an overlapping btree with low/high key pairs and realtime-specific pointer types.

## Important APIs/Data Structures
- `XFS_RTRMAP_BLOCK_LEN` defines the incore/non-root btree header length.
- Cursor and lifecycle declarations include `xfs_rtrmapbt_init_cursor`, staged cursor/commit, cursor cache init/destroy, `xfs_rtrmapbt_create`, and `xfs_rtrmapbt_init_rtsb`.
- Geometry/reservation declarations include `xfs_rtrmapbt_maxrecs`, `xfs_rtrmapbt_droot_maxrecs`, `xfs_rtrmapbt_maxlevels_ondisk`, `xfs_rtrmapbt_compute_maxlevels`, `xfs_rtrmapbt_calc_size`, and `xfs_rtrmapbt_calc_reserves`.
- Inline helpers locate records, low keys, high keys, and pointers in incore blocks and ondisk roots.
- Optional in-memory btree APIs expose `xfs_rtrmapbt_mem_cursor` and `xfs_rtrmapbt_mem_init`.

## Control Flow
Consumers use this header when creating cursors, formatting inode roots, flushing roots to disk, staging replacement btrees, or calculating space. Address helpers are level-sensitive by caller convention: leaves use records, internal nodes use paired keys and pointers. Space helpers branch on root level to size leaf records versus internal key/pointer arrays.

## Dependencies
The header assumes XFS format structures for `struct xfs_rmap_rec`, `struct xfs_rmap_key`, `struct xfs_rtrmap_root`, `struct xfs_btree_block`, and `xfs_rtrmap_ptr_t`. It also depends on `struct xfbtree` and buffer-target declarations for in-memory builds.

## Integration Points
Implemented by `xfs_rtrmap_btree.c` and used by RTG inode management, inode format/flush code, repair/staging, reservation calculations, and superblock mount setup. Several helpers are intended for userspace, so the layout contract spans kernel and xfsprogs-style code.

## Risks
Overlapping btree roots store two keys per pointer, making the key and pointer address formulas easy to misuse. The incore root includes the generic long btree header, while the ondisk root uses `struct xfs_rtrmap_root`; callers must not interchange the helpers. In-memory APIs depend on build-time configuration.

## Test/Build Signals
Compile coverage should include kernel and userspace consumers. Runtime validation comes from btree buffer verifiers, inode-root format/flush tests, repair-generated staged trees, and RTG rmap initialization for realtime superblock ownership.
