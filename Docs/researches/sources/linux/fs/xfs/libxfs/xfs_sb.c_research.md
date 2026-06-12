# Research: sources/linux/fs/xfs/libxfs/xfs_sb.c

## Purpose
This file implements physical superblock conversion, validation, verification, logging, syncing, geometry reporting, and mount-time cached geometry setup. It is the central libxfs implementation for interpreting `struct xfs_dsb` on disk as `struct xfs_sb` in memory and for enforcing feature/geometry constraints.

## Important APIs/Data Structures
- `xfs_sb_good_version`, `xfs_sb_version_to_features`, `xfs_validate_rt_geometry`, `xfs_validate_stripe_geometry`, `xfs_compute_rextslog`, and `xfs_compute_rgblklog` validate versions and geometry.
- `xfs_sb_from_disk`, `xfs_sb_to_disk`, and quota conversion helpers translate endian/layout differences.
- `xfs_sb_buf_ops` and `xfs_sb_quiet_buf_ops` provide read/write buffer verification.
- `xfs_sb_mount_common`, `xfs_sb_mount_rextsize`, and `xfs_mount_sb_set_rextsize` populate cached mount geometry and btree record limits.
- `xfs_log_sb`, `xfs_sync_sb`, `xfs_sync_sb_buf`, and `xfs_update_secondary_sbs` persist primary/secondary superblocks.
- `xfs_fs_geometry`, `xfs_sb_read_secondary`, and `xfs_sb_get_secondary` serve ioctl and secondary-superblock workflows.

## Control Flow
Read verification optionally checks CRC, converts disk fields without quota normalization, validates common geometry/features, then applies read-specific feature-mask rules. Write verification validates common/write-specific state, updates LSN from the buffer log item, and refreshes CRC for v5 superblocks. Mount setup computes block masks, AG/RTG group geometry, realtime bitmap sizing, and btree min/max records. Superblock logging refreshes lazy counters, serializes to disk format, tags the buffer, and logs the full disk superblock.

## Dependencies
This file depends on format definitions, log and buffer infrastructure, allocation/inode/rmap/refcount/realtime btree geometry, quota semantics, health flags, metadir/RTG/zoned feature fields, and transaction APIs. It calls into `xfs_rtgroup.c` via `xfs_log_rtsb` when syncing realtime superblocks.

## Integration Points
It is used by mount, growfs, log recovery, filesystem sync, ioctl geometry reporting, secondary superblock repair/update, realtime group initialization, and transaction reservation setup that relies on cached max-record arrays.

## Risks
Superblock validation has many feature interactions: metadir requires RTG validation and exchange-range, zoned imposes realtime constraints, and v4/v5 quota fields differ. Changing conversion logic can alter ondisk compatibility. Lazy counter logging can write approximate values except at unmount/recovery. Secondary superblock update intentionally continues after errors to avoid leaving repair with a misleading majority.

## Test/Build Signals
Signals include mount rejection errors (`-EWRONGFS`, `-EINVAL`, `-EFSCORRUPTED`, `-EFSBADCRC`), verifier reports, xfs_repair-visible secondary superblock consistency, geometry ioctl output, and mount tests covering v4, v5, metadir, rtgroups, zoned, reflink/rmap, and quota variants.
