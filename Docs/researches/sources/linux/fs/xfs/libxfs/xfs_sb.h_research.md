# Research: sources/linux/fs/xfs/libxfs/xfs_sb.h

## Purpose
This header declares the public superblock helper interface implemented by `xfs_sb.c`. It exposes conversion, validation, geometry, logging, syncing, and secondary-superblock APIs used across libxfs and the kernel XFS implementation.

## Important APIs/Data Structures
- Logging/syncing: `xfs_log_sb`, `xfs_sync_sb`, and `xfs_sync_sb_buf`.
- Mount setup: `xfs_sb_mount_common`, `xfs_sb_mount_rextsize`, and `xfs_mount_sb_set_rextsize`.
- Disk conversion and quota normalization: `xfs_sb_from_disk`, `xfs_sb_to_disk`, and `xfs_sb_quota_from_disk`.
- Feature/version APIs: `xfs_sb_good_version` and `xfs_sb_version_to_features`.
- Geometry and validation: `xfs_fs_geometry`, `xfs_validate_stripe_geometry`, `xfs_validate_rt_geometry`, `xfs_compute_rextslog`, and `xfs_compute_rgblklog`.
- Secondary superblock IO: `xfs_update_secondary_sbs`, `xfs_sb_read_secondary`, and `xfs_sb_get_secondary`.

## Control Flow
The header itself contains no control flow beyond declarations and `XFS_FS_GEOM_MAX_STRUCT_VER`. Callers typically validate/convert a superblock during mount, initialize cached mount geometry, and use logging/sync helpers when persistent state changes.

## Dependencies
It forward-declares mount, superblock, disk superblock, transaction, geometry, and per-AG types. Concrete definitions come from the broader XFS format and mount headers included by users.

## Integration Points
This header is included by mount code, transaction code, growfs paths, ioctl geometry handlers, verifier users, and realtime group/superblock synchronization paths. It is also a stable libxfs-facing boundary for userspace tooling that needs superblock conversion or validation behavior.

## Risks
Because the header centralizes declarations used broadly, signature changes ripple through mount, recovery, ioctl, and userspace libxfs code. `XFS_FS_GEOM_MAX_STRUCT_VER` must remain aligned with `xfs_fs_geometry` output fields.

## Test/Build Signals
Compile failures quickly expose declaration/signature drift. Runtime validation comes from mount tests, geometry ioctl tests, superblock sync tests, and secondary superblock read/update paths.
