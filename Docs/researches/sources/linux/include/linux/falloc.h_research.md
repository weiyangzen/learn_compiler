# Research: sources/linux/include/linux/falloc.h

## Purpose
This header bridges kernel fallocate support with legacy XFS-compatible space reservation ioctls.

## Important APIs/Data Structures
`struct space_resv` describes reservation type, origin, start, length, system id, pid, and reserved padding. The ioctl constants `FS_IOC_RESVSP`, `FS_IOC_UNRESVSP`, `FS_IOC_RESVSP64`, `FS_IOC_UNRESVSP64`, and `FS_IOC_ZERO_RANGE` encode that structure. `FALLOC_FL_MODE_MASK` aggregates supported fallocate modes such as punch, collapse, zero, insert, unshare, and write-zeroes.

## Control Flow
The header declares constants only. Filesystem ioctl and fallocate handlers use the masks to validate user mode bits before dispatching filesystem-specific range operations.

## Dependencies
It depends on `uapi/linux/falloc.h` for public fallocate flags and on ioctl encoding macros available in the kernel headers.

## Integration Points
VFS and filesystem code use this header when accepting legacy space reservation ioctls and when validating mode arguments shared with userspace.

## Risks
ABI layout is sensitive, especially the `CONFIG_X86_64` `space_resv_32` compatibility layout with packed 64-bit fields.

## Test/Build Signals
Build signals are ioctl users compiling on native and x86_64 compat configurations. Runtime signals are fallocate and XFS-style reservation ioctl tests covering valid and invalid mode combinations.
