# Research: sources/linux/fs/xfs/xfs_ioctl32.c

## Purpose
This file implements 32-bit compatibility handling for XFS ioctls on 64-bit kernels. It translates compat request structures, pointer fields, timestamp and stat layouts, and architecture-specific alignment differences before delegating to native XFS helpers.

## Important APIs and Data Structures
The main entry point is `xfs_file_compat_ioctl`. Important helpers include `xfs_compat_ioc_fsbulkstat`, `xfs_fsbulkstat_one_fmt_compat`, `xfs_fsinumbers_fmt_compat`, `xfs_ioctl32_bstat_copyin`, `xfs_compat_handlereq_copyin`, `xfs_compat_attrlist_by_handle`, and `xfs_compat_attrmulti_by_handle`. It uses compat structures from `xfs_ioctl32.h`, native `struct xfs_fsop_bulkreq`, `struct xfs_ibulk`, `struct xfs_swapext`, and handle/xattr request structures.

## Control Flow
The compat dispatcher traces the command and switches on compat ioctl numbers. Alignment-sensitive geometry and growfs commands are copied into native structures before calling native grow helpers. Bulkstat commands translate compat pointers, choose compat or native output formatters for x32 ABI, call `xfs_bulkstat`, `xfs_bulkstat_one`, or `xfs_inumbers`, and copy cursors/counts back. Handle and attr-by-handle commands translate embedded compat pointers before using native handle and xattr helpers. Unrecognized commands fall through to the native ioctl path with the compat pointer value.

## Dependencies
The file depends on Linux compat pointer APIs, user-copy helpers, native XFS ioctl helpers, bulkstat/inumbers backends, filesystem growth helpers, handle operations, xattr operations, mount write access, and the compat ABI declarations in `xfs_ioctl32.h`.

## Integration Points
`xfs_file_compat_ioctl` is declared in `xfs_ioctl.h` and installed by the XFS file operations layer. Native implementations in `xfs_ioctl.c` provide shared handlers for swapext, getversion, fallback commands, and many delegated operations. `xfs_itable.c` supplies the bulkstat and inumbers walkers behind the compat formatters.

## Risks
The primary risks are ABI layout mistakes, especially timestamp width, x86_64 packed alignment, x32 ABI output layout, and embedded user pointer conversion. Bulk copy boundaries for `swapext` must stop before the translated `sx_stat` field. Attribute multi-op handling must cap array size to avoid overflow or excessive allocation.

## Test and Build Signals
Build signals include `CONFIG_COMPAT` and architecture-specific `BROKEN_X86_ALIGNMENT` coverage. Runtime signals include 32-bit userspace tests for legacy bulkstat, inumbers, filesystem geometry, growfs, handle ioctls, attrlist/attrmulti by handle, swapext, and native fallback commands returning the same semantics as 64-bit callers.
