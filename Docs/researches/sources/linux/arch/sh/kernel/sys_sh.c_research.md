# Research: sources/linux/arch/sh/kernel/sys_sh.c

## Purpose
Implements SH-specific syscall wrappers whose calling conventions differ from the generic in-kernel helpers.

## Important APIs/Data Structures
- Key functions: `old_mmap()`, `sys_mmap2()`, `sys_cacheflush()`
- Syscall-facing entry points: `old_mmap()`, `sys_mmap2()`, `sys_cacheflush()`

## Control Flow
old_mmap() and sys_mmap2() validate offset alignment then translate units before calling ksys_mmap_pgoff(). sys_cacheflush() validates the requested region against the current process VMA layout, performs the requested D-cache operation, and optionally flushes the I-cache.

## Dependencies
- Included headers indicate dependencies on `linux/errno.h`, `linux/sched.h`, `linux/mm.h`, `linux/smp.h`, `linux/sem.h`, `linux/msg.h`, `linux/shm.h`, `linux/stat.h`, `linux/syscalls.h`, `linux/mman.h`.

## Integration Points
Forms part of the SH syscall ABI alongside syscalls_32.S and sys_sh32.c. It also bridges userspace cache control requests into architecture cache-maintenance primitives.

## Risks
Syscall wrappers are user ABI surfaces. Alignment or bounds mistakes can break userspace compatibility or expose invalid cache maintenance over arbitrary addresses.

## Test/Build Signals
- Build signals are the exported syscall entry symbols from the linker’s syscall table integration. Runtime signals are correct mmap compatibility behavior and successful cacheflush syscalls that reject invalid ranges.
