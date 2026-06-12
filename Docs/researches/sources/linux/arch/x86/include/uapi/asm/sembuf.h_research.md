# Research: sources/linux/arch/x86/include/uapi/asm/sembuf.h

## Purpose
Defines the x86 SysV semaphore ABI structure layout.

## Important APIs/Data Structures
The key local data structure is `struct semid64_ds`, built on `ipc64_perm`.

## Control Flow
Declarative only. Kernel and userspace rely on the structure layout when exchanging semaphore metadata through IPC syscalls.

## Dependencies
Includes `asm/ipcbuf.h`.

## Integration Points
Supplies the x86-specific ABI form of SysV semaphore metadata for libc and IPC tools.

## Risks
Structure layout drift breaks compatibility between kernel and userspace, especially across 32/64-bit boundaries.

## Test/Build Signals
Build signal is exported-header compilation. Runtime signal is correct SysV semaphore stat/set behavior.
