# Research: sources/linux/include/linux/blkpg.h

## Purpose
`blkpg.h` is the in-kernel wrapper around UAPI partition table and disk geometry ioctl definitions. Its local contribution is compatibility support for 32-bit userspace issuing block partition ioctls on a 64-bit kernel.

## Important APIs/Data Structures
- Includes UAPI definitions from `<uapi/linux/blkpg.h>`.
- When `CONFIG_COMPAT` is enabled, defines `struct blkpg_compat_ioctl_arg` with compatible integer and pointer fields: `op`, `flags`, `datalen`, and `data`.

## Control Flow
There is no executable logic in this header. Compat ioctl handlers use `blkpg_compat_ioctl_arg` to translate the 32-bit layout into the native UAPI structure before performing partition operations.

## Dependencies
It includes `linux/compat.h` and `uapi/linux/blkpg.h`. The UAPI header supplies the operation codes and native ioctl argument definitions.

## Integration Points
Block device ioctl paths include this header when implementing partition add/delete/resize operations and compat ioctl translation. It connects to `blkdev.h` through `block_device_operations` ioctl and compat ioctl hooks.

## Risks
The key risk is ABI mismatch between native and compat structures, especially pointer width and alignment. Any UAPI changes must preserve compatibility translation. Non-compat builds must not reference the compat-only struct.

## Test/Build Signals
Build with and without `CONFIG_COMPAT`. Runtime signals include successful partition ioctls from 32-bit userspace on 64-bit kernels and no structure-size warnings in compat handlers.
