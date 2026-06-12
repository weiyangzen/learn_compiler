# Research: sources/linux/arch/mips/include/uapi/asm/sembuf.h

## Purpose
Defines the exported MIPS SysV semaphore descriptor layout. It wraps generic IPC permissions into the exact semaphore ABI structure.

## Important APIs/Data Structures
Key structs: `struct semid64_ds`, `struct ipc64_perm`.

## Control Flow
Type declaration only.

## Dependencies
Direct dependencies: `asm/ipcbuf.h`. These includes show whether the header is binding to generic kernel helpers, other MIPS arch contracts, or exported uapi definitions.

## Integration Points
Used by SysV semaphore control paths on both the kernel and userspace sides.

## Risks
Structure-layout drift breaks semaphore control syscalls for existing binaries.

## Test/Build Signals
The file is mostly declarative and is centered on exported types rather than callable code paths.
