# Research: sources/linux/fs/xfs/xfs_ioctl.c

## Purpose
This file implements the native XFS file ioctl dispatcher and supporting handlers for filesystem geometry, bulk inode queries, inode attributes, extent maps, extent swaps, labels, reserved blocks, EOF block trimming, growth, handles, scrub, health, verification, and exchange-range operations.

## Important APIs and Data Structures
The main entry point is `xfs_file_ioctl`. Exported helpers include `xfs_ioc_swapext`, `xfs_fileattr_get`, `xfs_fileattr_set`, `xfs_fsbulkstat_one_fmt`, and `xfs_fsinumbers_fmt`. Key request structures include `struct xfs_fsop_bulkreq`, `struct xfs_bulk_ireq`, `struct xfs_ibulk`, `struct file_kattr`, `struct getbmapx`, `struct xfs_swapext`, `struct xfs_fs_eofblocks`, and `struct xfs_fsop_resblks`.

## Control Flow
`xfs_file_ioctl` traces the request, switches on the ioctl command, validates capabilities and mount state where needed, copies request structures from userspace, delegates to XFS subsystems, and copies results back. Legacy bulkstat routes through `xfs_ioc_fsbulkstat`; v5 bulkstat and inumbers use `xfs_bulk_ireq_setup`, `xfs_bulkstat`, or `xfs_inumbers`, then update the request header. File attribute changes allocate quota resources, prepare DAX cache invalidation if needed, allocate an inode-change transaction, validate project IDs and extent-size hints, update flags and quota ownership, and commit. Map, label, reservation, growfs, handle, and maintenance ioctls each perform their own write-access and capability checks before delegation.

## Dependencies
This file depends on XFS inode walking and inode table code, quota, transactions, geometry helpers, allocation group and realtime group geometry, fsmap, scrub, handle operations, xattrs, block garbage collection, filesystem growth, discard, reflink/exchange-range code, health monitoring, media verification, zoned allocation state, and Linux user-copy and fileattr APIs.

## Integration Points
The file is wired into regular file operations as the native ioctl path and is declared by `xfs_ioctl.h`. Bulkstat and inumbers integrate with `xfs_itable.c` and `xfs_iwalk.c` via formatter callbacks. `xfs_fileattr_get` and `xfs_fileattr_set` are installed in inode operation tables from `xfs_iops.c`. The compat ioctl implementation calls back into native helpers for shared behavior.

## Risks
Most handlers cross the userspace/kernel boundary, so size validation, reserved-field checks, pointer copies, and overflow checks are central. Attribute updates must coordinate quota allocation, DAX state, realtime flags, project IDs, and extent-size hints without partially committing invalid inode state. Commands that alter filesystem-wide state need correct write access and capability enforcement. Some ioctls intentionally return positive success byte counts, so the dispatcher must preserve negative-only error conventions.

## Test and Build Signals
Build signals include successful compilation with the broad XFS ioctl dependency set and matching declarations in `xfs_ioctl.h`. Runtime signals include xfstests coverage for bulkstat/inumbers, fs geometry, fs label updates, getbmap, swapext, growfs, reserved blocks, handle-based operations, scrub ioctls, EOF block trimming, and correct `-EPERM`, `-EFAULT`, `-EINVAL`, `-EROFS`, `-EIO`, or `-ENOTTY` behavior for invalid inputs.
