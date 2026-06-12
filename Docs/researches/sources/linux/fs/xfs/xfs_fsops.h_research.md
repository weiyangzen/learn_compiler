# Research: sources/linux/fs/xfs/xfs_fsops.h

## Purpose
This header declares XFS filesystem-level operation helpers used by ioctl, mount, reserve, and shutdown paths.

## Important APIs and Data Structures
- `xfs_growfs_data` grows or changes data-section geometry and inode percentage limits.
- `xfs_growfs_log` is the log grow operation entry point.
- `xfs_reserve_blocks` adjusts free-block reserve counters.
- `xfs_fs_goingdown` handles user-requested shutdown modes.
- `xfs_fs_reserve_ag_blocks` and `xfs_fs_unreserve_ag_blocks` manage per-AG and metadata reservation pools.

## Control Flow
There is no executable control flow in the header. The prototypes support ioctl dispatch and mount lifecycle code that call into `xfs_fsops.c`.

## Dependencies
The declarations depend on `struct xfs_mount`, ioctl input structs such as `struct xfs_growfs_data` and `struct xfs_growfs_log`, `enum xfs_free_counter`, and fixed-width integer types.

## Integration Points
The header is included by ioctl code, mount code, and any internal subsystem that needs to reserve filesystem blocks or trigger goingdown behavior.

## Risks
Callers must enforce or rely on the implementation's privilege, locking, and shutdown checks. Reserve-counter callers must pass the correct `enum xfs_free_counter` because the implementation asserts it is in range.

## Test and Build Signals
Build tests should confirm the prototypes match the implementation. Functional tests should drive these calls through the public XFS ioctl surface where possible.
