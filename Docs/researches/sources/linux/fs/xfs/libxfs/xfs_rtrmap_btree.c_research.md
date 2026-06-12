# Research: sources/linux/fs/xfs/libxfs/xfs_rtrmap_btree.c

## Purpose
This file implements the realtime reverse-mapping btree, an inode-rooted overlapping btree that records ownership of realtime extents. It is similar to the allocation-group rmap btree but stores roots in RTG metadata inodes and can also provide an in-memory btree variant for temporary construction/repair.

## Important APIs/Data Structures
- `xfs_rtrmapbt_ops` defines the inode btree operations, including overlapping geometry, two-key internal pointers, record/key comparators, verifier ops, and root reallocation.
- `xfs_rtrmapbt_mem_ops` and `xfs_rtrmapbt_mem_cursor` are available under `CONFIG_XFS_BTREE_IN_MEM`.
- `xfs_rtrmapbt_init_cursor`, `xfs_rtrmapbt_commit_staged_btree`, `xfs_rtrmapbt_create`, and `xfs_rtrmapbt_init_rtsb` manage cursors, staged roots, metadata inode creation, and RTSB ownership mapping.
- `xfs_iformat_rtrmap`, `xfs_rtrmapbt_to_disk`, and `xfs_iflush_rtrmap` convert inode-root data.
- `xfs_rtrmap_highest_rgbno` reads the high key from the root to determine the highest tracked RTG block.

## Control Flow
Cursor initialization locks onto `rtg_rmap(rtg)` and sets height from the inode fork root. Key derivation strips unwritten state from comparison keys but preserves owner and fork/BMBT attributes. Verifiers check CRC, magic, rmap feature availability, v5 btree headers, and maxlevels. Root conversion copies either records for leaves or low/high key pairs plus pointers for internal nodes. In-memory verification permits construction even before the ondisk rmap feature is active, bounded by either mount maxlevels or ondisk maximum.

## Dependencies
The file depends on btree core/staging, rmap record packing, realtime group accessors, inode/metafile allocation, transaction logging, in-memory btree helpers, buffer verification, health flags, and mount cached arrays `m_rtrmap_mxr/mnr/maxlevels`.

## Integration Points
`xfs_rtgroup.c` uses `xfs_rtrmapbt_create` as the RTG rmap inode initializer. Superblock code computes max records during mount. Reservation code sizes realtime rmap operations. Repair/build flows can use staged roots and in-memory btrees. `xfs_rtrmapbt_init_rtsb` integrates realtime superblock ownership into the rmap tree.

## Risks
Overlapping btree layout doubles keys per pointer, so root sizing and pointer movement are error-prone. Offset comparison intentionally masks unwritten state; changing that could alter key ordering. Reflink can create enormous theoretical rmap counts, so maxlevel calculations rely on device-space constraints. `xfs_rtrmap_highest_rgbno` assumes a non-empty valid root and an initialized cursor.

## Test/Build Signals
Signals include btree verifier errors, inode sickness on malformed roots, cursor cache init failure, in-memory btree validation under `CONFIG_XFS_BTREE_IN_MEM`, and mount/reservation behavior on rmapbt, rtreflink, and RTG-enabled filesystems.
