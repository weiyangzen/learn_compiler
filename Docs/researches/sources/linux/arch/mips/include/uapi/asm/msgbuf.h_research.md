# Research: sources/linux/arch/mips/include/uapi/asm/msgbuf.h

## Purpose
Defines the MIPS userspace message-queue descriptor layout. It wraps generic IPC permission structures into the exact exported SysV message ABI.

## Important APIs/Data Structures
Key structs: `struct msqid64_ds`, `struct ipc64_perm`.

## Control Flow
Type declaration only.

## Dependencies
Direct dependencies: `asm/ipcbuf.h`. These includes show whether the header is binding to generic kernel helpers, other MIPS arch contracts, or exported uapi definitions.

## Integration Points
Used by SysV IPC userspace and the kernel IPC implementation when copying structures across the ABI boundary.

## Risks
Layout mistakes break compatibility for message queue control syscalls.

## Test/Build Signals
The file is mostly declarative and is centered on exported types rather than callable code paths.
