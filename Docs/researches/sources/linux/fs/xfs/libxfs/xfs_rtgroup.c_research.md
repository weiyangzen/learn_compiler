# Research: sources/linux/fs/xfs/libxfs/xfs_rtgroup.c

## Purpose
This file implements incore realtime group management for XFS, including group geometry calculation, allocation/freeing of `struct xfs_rtgroup` objects, locking and transaction joining for per-RTG metadata inodes, creation/loading of RTG metafiles, and verification/logging of realtime superblock buffers. It is the main implementation bridge between generic group infrastructure and the realtime metadata layout.

## Important APIs/Data Structures
- `xfs_rtgroup_alloc`, `xfs_rtgroup_free`, `xfs_initialize_rtgroups`, and `xfs_free_rtgroups` allocate and insert/remove RTG objects through generic `xfs_group_*` helpers.
- `xfs_rtgroup_calc_geometry`, `xfs_rtgroup_extents`, and `xfs_update_last_rtgroup_size` compute cached extents, block count, and minimum usable block for each RTG.
- `xfs_rtgroup_lock`, `xfs_rtgroup_unlock`, and `xfs_rtgroup_trans_join` coordinate locks for bitmap, summary, rmap, and refcount metadata inodes.
- `struct xfs_rtginode_ops` maps `enum xfs_rtg_inodes` slots to names, metafile types, health flags, valid fork formats, feature predicates, and create callbacks.
- `xfs_rtsb_buf_ops`, `xfs_update_rtsb`, and `xfs_log_rtsb` handle realtime superblock verification and logging.

## Control Flow
Group initialization loops from `first_rgno` to `end_rgno`, allocating each RTG and unwinding on failure. RTG metadata inode loading first checks feature enablement, then chooses legacy superblock inode numbers for non-RTG filesystems or metadir paths for RTG-enabled filesystems. Creation uses `xfs_metadir_start_create`, `xfs_metadir_create`, a type-specific initializer, and `xfs_metadir_commit`, with explicit cancel/irele cleanup paths. Realtime superblock reads verify CRC then common fields plus filesystem identity; writes verify common structure and refresh CRC.

## Dependencies
The file depends on mount/superblock state (`xfs_mount`, `xfs_sb`), generic group helpers, inode and transaction APIs, metadir/metafile support, realtime bitmap/summary creation, realtime rmap/refcount btree creation, health reporting, buffer verification, and feature predicates such as `xfs_has_rtgroups`, `xfs_has_zoned`, `xfs_has_rmapbt`, and `xfs_has_reflink`.

## Integration Points
It exposes APIs declared in `xfs_rtgroup.h`, plugs realtime superblock ops into `xfs_shared.h`, is called by mount/growfs/recovery paths to initialize and resize RTGs, and supplies RTG inode creation callbacks used for bitmap, summary, rmap, and refcount metadata. `xfs_log_rtsb` integrates with superblock sync paths in `xfs_sb.c`.

## Risks
Incorrect RTG geometry can mis-address realtime blocks, especially for the final group and the first group when an RTSB consumes the first realtime extent. Lock flag misuse can deadlock or leave metadata inodes unjoined. Metadata inode load/create must maintain project ID, format, metadir, and lockdep invariants; otherwise health flags and corruption paths may fire. RTSB identity checks must stay aligned with primary superblock UUID and label handling.

## Test/Build Signals
Build coverage requires `CONFIG_XFS_RT`; the header provides no-op fallbacks otherwise. Runtime signals include verifier failures from `xfs_rtsb_buf_ops`, `-EFSCORRUPTED` on bad metadata inode state, metadir sickness flags, and mount/growfs/recovery paths that exercise RTG initialization and last-group resizing.
