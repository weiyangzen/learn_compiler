# Research: sources/linux/arch/x86/include/uapi/asm/msgbuf.h

## Purpose
Defines the x86 message-queue ABI structure layout used by System V IPC.

## Important APIs/Data Structures
The key local structure is `struct msqid64_ds`, built on `ipc64_perm` and generic message-buffer conventions.

## Control Flow
Declarative only. Kernel and userspace agree on this layout when exchanging SysV message queue metadata.

## Dependencies
Includes `asm-generic/msgbuf.h` and `asm/ipcbuf.h`.

## Integration Points
Supplies the x86-specific ABI form for SysV IPC message-queue stat/set operations.

## Risks
Structure layout mistakes break 32/64-bit compatibility for IPC tooling and libc wrappers.

## Test/Build Signals
Build signal is successful inclusion by userspace headers. Runtime signal is correct SysV IPC metadata exchange.
