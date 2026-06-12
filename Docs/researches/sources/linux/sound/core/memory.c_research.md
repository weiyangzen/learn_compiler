# Research: sources/linux/sound/core/memory.c

## Purpose
This file provides helper functions for copying between user/iov_iter buffers and MMIO space. It wraps architecture-sensitive I/O memory access behind ALSA-exported helpers.

## Important APIs/Data Structures
Public APIs are `copy_to_user_fromio()`, `copy_to_iter_fromio()`, `copy_from_user_toio()`, and `copy_from_iter_toio()`. They use `struct iov_iter` for iterator-based copies and small stack buffers on architectures that cannot directly treat I/O memory as normal memory.

## Control Flow
User-buffer helpers import a user buffer into an iterator, then call the iterator helper. On i386 and SPARC32, copies delegate directly to `copy_to_iter()` or `copy_from_iter()` with forced pointer casts. Other architectures loop in 256-byte chunks, using `memcpy_fromio()` or `memcpy_toio()` at the MMIO boundary and iterator copies at the user/buffer boundary.

## Dependencies
It depends on Linux uaccess, iov_iter, I/O memory accessors, and ALSA export infrastructure.

## Integration Points
Drivers and ALSA core paths that expose MMIO-backed buffers can use these helpers for read/write paths without open-coding architecture-specific copying.

## Risks
Partial iterator copies return the number of bytes completed for iter helpers, while user wrappers convert short copies to `-EFAULT`. The stack buffer is fixed at 256 bytes; future changes must preserve bounded stack use. Pointer arithmetic on `void __iomem *` is compiler-extension dependent but common in kernel code.

## Test/Build Signals
Build signals are architecture-specific warnings around `__iomem` casts. Runtime validation is successful read/write of MMIO-backed regions, including partial user fault handling and iterator short-copy behavior.
