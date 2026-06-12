# Research: sources/linux/fs/xfs/libxfs/xfs_refcount_btree.h

## Purpose
`xfs_refcount_btree.h` declares the on-disk layout helpers and public btree-management APIs for the per-AG refcount btree.

## Important APIs and Data Structures
- `XFS_REFCOUNT_BLOCK_LEN` defines the v5 short-form btree block header size used by refcount blocks.
- `XFS_REFCOUNT_REC_ADDR`, `XFS_REFCOUNT_KEY_ADDR`, and `XFS_REFCOUNT_PTR_ADDR` compute record, key, and pointer positions inside a btree block.
- Public APIs include `xfs_refcountbt_init_cursor`, `xfs_refcountbt_maxrecs`, `xfs_refcountbt_compute_maxlevels`, `xfs_refcountbt_calc_size`, `xfs_refcountbt_max_size`, `xfs_refcountbt_calc_reserves`, `xfs_refcountbt_commit_staged_btree`, `xfs_refcountbt_maxlevels_ondisk`, and cursor-cache init/destroy functions.

## Control Flow
Callers use the cursor constructor to enter the generic btree layer with refcount-specific callbacks. Mount or geometry setup computes maxlevels and max records before runtime mutations. Repair or rebuild code can construct a staged tree and then commit its fake root through the staged commit API.

## Dependencies
The header forward-declares XFS buffers, btree cursors, mounts, per-AG state, and staged fake-root structures. The address macros depend on the packed on-disk refcount record, key, and pointer types supplied by the XFS format definitions.

## Integration Points
This header is consumed by refcount mutation code and mount/reservation setup. The address macros are explicitly noted as userspace-visible even when not referenced by kernel code, making them part of the libxfs shared layout contract.

## Risks
The pointer arithmetic macros encode the on-disk block layout directly; any format change must keep these formulas synchronized. Maxlevel and reserve APIs are feature-sensitive because refcount btrees only exist for reflink-capable filesystems.

## Test and Build Signals
Compile-time coverage should validate that the on-disk type sizes and cursor declarations match the implementation. Runtime signals include successful refcount cursor creation, correct max-record calculations for leaf and internal nodes, and staged-tree commits that update AGF refcount fields.
