# Research: sources/linux/fs/xfs/libxfs/xfs_rtrefcount_btree.c

## Purpose
This file implements the realtime refcount btree, an inode-rooted btree that tracks sharing/refcount state for realtime extents. It mirrors the regular refcount btree model but stores its root in a per-RTG metadata inode and uses realtime group geometry and metafile allocation.

## Important APIs/Data Structures
- `xfs_rtrefcountbt_ops` defines the btree behavior: record/key sizes, cursor duplication, block allocation/freeing, key comparisons, verifier ops, contiguity checks, and inode-root reallocation.
- `xfs_rtrefcountbt_init_cursor` creates a cursor over `rtg_refcount(rtg)`.
- `xfs_rtrefcountbt_commit_staged_btree` installs a staged fake-root fork into the real metadata inode.
- `xfs_rtrefcountbt_maxrecs`, `xfs_rtrefcountbt_droot_maxrecs`, `xfs_rtrefcountbt_compute_maxlevels`, `xfs_rtrefcountbt_calc_size`, and `xfs_rtrefcountbt_calc_reserves` compute geometry and reservations.
- `xfs_iformat_rtrefcount`, `xfs_rtrefcountbt_to_disk`, and `xfs_iflush_rtrefcount` convert between ondisk dinode-root format and incore btree-root format.
- `xfs_rtrefcountbt_create` initializes an empty metadata-btree inode root.

## Control Flow
Cursor setup asserts the refcount inode is locked, allocates a cursor using cached maxlevels, attaches the inode and held RTG group, and derives current height from the root. Record initialization encodes refcount domain into the startblock. Read verification checks CRC, magic, reflink feature availability, v5 btree header, and level bounds; write verification validates before recomputing CRC. Dinode formatting validates feature/level/space, allocates the incore root, and copies records or key/pointer arrays. Staged commit destroys the real fork, shallow-copies the staged fork, logs the inode, and commits fake-root state.

## Dependencies
The implementation depends on btree core/staging, refcount encoding, realtime group accessors, transaction/inode logging, metafile btree block allocation, buffer checksum/error helpers, health flags, and mount cached arrays `m_rtrefc_mxr/mnr/maxlevels`.

## Integration Points
`xfs_rtgroup.c` calls `xfs_rtrefcountbt_create` through RTG inode ops. Superblock mount setup computes `m_rtrefc_mxr/mnr`; reservation code uses `m_rtrefc_maxlevels` and `xfs_rtrefcountbt_calc_reserves`. Buffer ops are exported through `xfs_shared.h` for verification.

## Risks
Root reallocation is delicate because pointer arrays are not adjacent to the generic btree header. Incorrect droot/broot sizing can corrupt the inode fork. Feature checks intentionally use broader reflink predicates for growfs sequencing; changing them can break creating metadata before the realtime volume is attached. Maxlevel/reservation underestimation can cause transaction overruns.

## Test/Build Signals
Build requires realtime reflink/refcount declarations and btree staging support. Runtime signals include btree verifier failures, inode core sickness from invalid root formatting, cursor cache init failure (`-ENOMEM`), and mount-time maxlevel/reservation calculations for rtreflink filesystems.
