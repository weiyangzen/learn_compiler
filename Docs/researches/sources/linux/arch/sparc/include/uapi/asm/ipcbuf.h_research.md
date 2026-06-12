# Research: sources/linux/arch/sparc/include/uapi/asm/ipcbuf.h

## Purpose
Defines the SPARC `ipc64_perm` layout shared with user space for SysV IPC objects.

## Important APIs/Data Structures
- `struct ipc64_perm` exposes key, uid/gid, creator ids, mode, sequence, and reserved padding with explicit 32-bit/64-bit differences.

## Control Flow
No executable flow; the structure is copied between kernel and userspace by SysV IPC syscalls.

## Dependencies
Depends on `<linux/posix_types.h>` for kernel integral types.

## Integration Points
Referenced by the SPARC message, semaphore, and shared-memory UAPI headers in this same directory.

## Risks
Structure layout is ABI-critical, especially the conditional padding for non-`__arch64__` builds. Any mismatch would corrupt SysV IPC metadata exchange.

## Test/Build Signals
Build signal is compile compatibility of IPC UAPI headers and libc/kernel agreement on structure size/alignment.
