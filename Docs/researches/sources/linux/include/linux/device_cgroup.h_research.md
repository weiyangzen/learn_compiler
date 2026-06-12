# Research: sources/linux/include/linux/device_cgroup.h

## Purpose
`device_cgroup.h` declares device cgroup/BPF permission checks for device-node access and mknod operations.

## Important APIs/data structures
Access bits are `DEVCG_ACC_MKNOD`, `DEVCG_ACC_READ`, `DEVCG_ACC_WRITE`, and `DEVCG_ACC_MASK`. Device type bits are `DEVCG_DEV_BLOCK`, `DEVCG_DEV_CHAR`, and `DEVCG_DEV_ALL`. When device cgroup or cgroup BPF is enabled, `devcgroup_check_permission()` is declared and inline helpers translate inode permission or mknod requests into type/major/minor/access checks.

## Control flow
VFS permission paths call `devcgroup_inode_permission()` for block/char device inodes and pass read/write bits. Mknod paths call `devcgroup_inode_mknod()` for block/char modes and pass mknod access. Non-device inodes and whiteout character devices bypass checks. Disabled builds return success.

## Dependencies
The header depends on `linux/fs.h` for inode, mode, permission masks, major/minor helpers, and whiteout device definitions. Behavior is gated by `CONFIG_CGROUP_DEVICE` or `CONFIG_CGROUP_BPF`.

## Integration points
It integrates VFS device-file operations with cgroup device access policy and BPF cgroup enforcement.

## Risks
Policy checks only apply to block/char devices; callers must use the right helper in permission and mknod paths. Disabled configurations permit all operations. Whiteout bypass is intentional for overlay filesystem semantics and should not be generalized.

## Test/build signals
Build signals include cgroup device/BPF enabled and disabled. Runtime signals include read/write/mknod allow and deny cases for block and char devices, non-device bypass, and whiteout mknod bypass.
