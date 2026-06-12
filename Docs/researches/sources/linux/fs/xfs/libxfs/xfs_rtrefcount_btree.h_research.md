# Research: sources/linux/fs/xfs/libxfs/xfs_rtrefcount_btree.h

## Purpose
This header exposes the realtime refcount btree interface and all address/size helpers needed to interpret incore and ondisk inode-root layouts. It separates generic btree block layout from the compact dinode-root format.

## Important APIs/Data Structures
- `XFS_RTREFCOUNT_BLOCK_LEN` defines the CRC long-btree block header size used for incore/non-root blocks.
- Cursor and lifecycle APIs include `xfs_rtrefcountbt_init_cursor`, `xfs_rtrefcountbt_stage_cursor`, `xfs_rtrefcountbt_commit_staged_btree`, cache init/destroy, and `xfs_rtrefcountbt_create`.
- Geometry APIs include `xfs_rtrefcountbt_maxrecs`, `xfs_rtrefcountbt_droot_maxrecs`, `xfs_rtrefcountbt_maxlevels_ondisk`, `xfs_rtrefcountbt_compute_maxlevels`, `xfs_rtrefcountbt_calc_size`, and `xfs_rtrefcountbt_calc_reserves`.
- Inline address helpers locate records, keys, and pointers in incore blocks and ondisk roots.
- Space helpers compute incore broot and ondisk droot byte lengths from level/record counts.

## Control Flow
Callers use the cursor APIs for normal btree operations and the format/flush APIs when reading or writing a metadata inode. Address helpers are index-based and assume callers provide the correct block flavor and max record count. Space helpers branch on `level > 0` because internal nodes store key/pointer pairs while leaves store records.

## Dependencies
The header depends on types from XFS format definitions: `struct xfs_refcount_rec`, `struct xfs_refcount_key`, `struct xfs_rtrefcount_root`, `struct xfs_btree_block`, and `xfs_rtrefcount_ptr_t`. It also depends on mount geometry for max-record calculations.

## Integration Points
Implemented by `xfs_rtrefcount_btree.c`, consumed by RTG metadata inode creation/loading, inode format/flush code, reservation sizing, and btree repair/staging paths. Some inline helpers are noted as used by userspace, so layout stability matters outside the kernel build.

## Risks
The incore and ondisk root layouts differ; mixing `droot_*` and `broot_*` helpers can address the wrong memory. Pointer placement depends on max records, not current records. The header exposes low-level memory arithmetic, so callers must validate root level and record count before using helpers.

## Test/Build Signals
Useful checks include compile coverage for all inline helpers, xfs_db/repair userspace consumers, inode-root format/flush tests, and kernel btree verifier paths that validate record ordering and root sizes.
