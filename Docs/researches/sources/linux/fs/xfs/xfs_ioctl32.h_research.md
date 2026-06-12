# Research: sources/linux/fs/xfs/xfs_ioctl32.h

## Purpose
This header defines the 32-bit compatibility ABI structures and ioctl command numbers used by XFS compat ioctl translation code.

## Important APIs and Data Structures
Important types include `compat_xfs_bstime_t`, `struct compat_xfs_bstat`, `struct compat_xfs_fsop_bulkreq`, `compat_xfs_fsop_handlereq_t`, `struct compat_xfs_swapext`, `compat_xfs_fsop_attrlist_handlereq_t`, `compat_xfs_attr_multiop_t`, and `compat_xfs_fsop_attrmulti_handlereq_t`. Under broken x86 alignment it also defines packed geometry, inogrp, and growfs structures. The header defines compat ioctl numbers such as `XFS_IOC_FSBULKSTAT_32`, `XFS_IOC_FSINUMBERS_32`, handle commands, attr-by-handle commands, growfs commands, and `XFS_IOC_SWAPEXT_32`.

## Control Flow
This header has no executable logic. Conditional compilation selects packed layouts for x86_64 alignment quirks and maps compat command numbers to the structures that `xfs_ioctl32.c` copies in and out.

## Dependencies
The header depends on `<linux/compat.h>` for `compat_uptr_t` and old 32-bit time types, XFS ABI types for shared field definitions, and architecture configuration for `CONFIG_X86_64`.

## Integration Points
`xfs_ioctl32.c` includes this header to interpret 32-bit ioctl payloads. The command numbers must match the user ABI expected by 32-bit XFS utilities and applications running on compat kernels.

## Risks
Any field ordering, packing, pointer-width, or ioctl-number mismatch can corrupt userspace ABI compatibility. The x86_64 packed variants exist because identical field sizes can still have incompatible alignment, so removing or changing those conditions is high risk.

## Test and Build Signals
Build signals include successful compat builds on x86_64 and non-x86 architectures. Runtime signals include 32-bit ioctl tests that verify structure sizes, pointer translation, bulkstat/inumbers output, handle operations, attr operations, and growfs input translation.
