# Research: sources/linux/fs/xfs/libxfs/xfs_rmap_btree.c

## Purpose
`xfs_rmap_btree.c` implements reverse-map btree cursor operations, verifiers, AGF root and block accounting, AGFL-backed block allocation/free, in-memory rmap btree support, staged-tree commit, geometry calculations, reserve calculations, and cursor cache lifecycle.

## Important APIs and Data Structures
- `xfs_rmapbt_ops` is the on-disk overlapping btree operation table.
- `xfs_rmapbt_buf_ops` verifies on-disk rmap btree buffers and CRCs.
- `xfs_rmapbt_init_cursor` creates per-AG rmap btree cursors.
- Optional in-memory support defines `xfs_rmapbt_mem_ops`, `xfs_rmapbt_mem_cursor`, and `xfs_rmapbt_mem_init`.
- `xfs_rmapbt_commit_staged_btree` installs rebuilt staged roots into the AGF.
- `xfs_rmapbt_maxrecs`, `xfs_rmapbt_maxlevels_ondisk`, `xfs_rmapbt_compute_maxlevels`, `xfs_rmapbt_calc_size`, `xfs_rmapbt_max_size`, and `xfs_rmapbt_calc_reserves` provide geometry and reservation information.

## Control Flow
Generic btree operations enter through the ops table. Root updates write `agf_rmap_root` and `agf_rmap_level`. New btree blocks are pulled from the AG freelist, marked reusable if busy, counted in `agf_rmap_blocks`, and charged to the rmapbt reservation; freed blocks return to the AGFL and are marked busy with discard skipped. Key callbacks order records by physical startblock, owner, and offset key, with the unwritten bit ignored for key comparisons. High keys extend physical and logical offsets across the record length where applicable.

## Dependencies
The implementation depends on generic btree, staged btree, AG allocation/free list, AG reservations, extent busy tracking, mount geometry arrays, rmap record packing from `xfs_rmap.h`, and optional in-memory btree support. It is tightly coupled to AGF fields that store rmap root, level, and block counts.

## Integration Points
`xfs_rmap.c` creates cursors from this file to mutate rmap records. Mount geometry setup calls maxlevel computation. Reservation setup calls `xfs_rmapbt_calc_reserves`. Online repair can build staged on-disk or in-memory trees and commit the new on-disk root. Buffer verification protects runtime reads and writes of rmap btree blocks.

## Risks
The rmap btree is overlapping, so each internal pointer stores low and high keys; key comparison must mask only the unwritten bit while preserving fork and bmbt identity. AGFL-backed allocation requires freelist availability before rmap shape changes. Maxlevel calculation is especially conservative for reflink because one physical block can have many logical owners. Reservation accounting reserves either one percent of the AG or enough for one block per record, which can materially affect free-space availability.

## Test and Build Signals
Build coverage should include rmapbt filesystems, reflink and non-reflink maxlevel paths, and optional `CONFIG_XFS_BTREE_IN_MEM`. Runtime signals include successful AGFL-backed splits, verifier rejection of bad magic/level/CRC, staged root commits, reserve calculations for internal-log AGs, and in-memory btree verification when configured.
