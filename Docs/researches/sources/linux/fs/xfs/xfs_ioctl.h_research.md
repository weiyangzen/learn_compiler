# Research: sources/linux/fs/xfs/xfs_ioctl.h

## Purpose
This header declares the XFS ioctl and file-attribute entry points shared between the native ioctl implementation, compat ioctl implementation, and inode operation setup.

## Important APIs and Data Structures
The header forward declares `struct xfs_bstat`, `struct xfs_ibulk`, and `struct xfs_inogrp`. It declares `xfs_ioc_swapext`, `xfs_fileattr_get`, `xfs_fileattr_set`, `xfs_file_ioctl`, `xfs_file_compat_ioctl`, `xfs_fsbulkstat_one_fmt`, and `xfs_fsinumbers_fmt`.

## Control Flow
There is no executable control flow in this header. It establishes callable interfaces so the VFS file operations can route native and compat ioctls into XFS, inode operation tables can install file attribute callbacks, and compat code can reuse native bulkstat formatter fallbacks.

## Dependencies
The declarations depend on types from XFS user ABI headers, Linux VFS structures, mount idmaps, dentries, and file attribute structures. Including C files are responsible for bringing those type definitions into scope.

## Integration Points
`xfs_ioctl.c` defines the native implementations. `xfs_ioctl32.c` defines `xfs_file_compat_ioctl` and reuses `xfs_ioc_swapext` plus formatter declarations. `xfs_iops.c` installs `xfs_fileattr_get` and `xfs_fileattr_set` in inode operation tables.

## Risks
Prototype drift between this header and the implementations would break ioctl dispatch or inode operation setup at build time. Because these APIs sit at user ABI boundaries, callers must preserve command semantics and data structure layout expectations in the implementation files.

## Test and Build Signals
Build signals are successful compilation of `xfs_ioctl.c`, `xfs_ioctl32.c`, and `xfs_iops.c` with this header. Runtime signals are indirect: native and compat ioctl dispatch work, and `FS_IOC_FSGETXATTR`/fileattr operations route through the declared callbacks.
