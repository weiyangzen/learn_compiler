# Research: sources/linux/arch/sparc/include/uapi/asm/msgbuf.h

## Purpose
Defines the SPARC `msqid64_ds` layout for SysV message queues.

## Important APIs/Data Structures
- `struct msqid64_ds` combines `struct ipc64_perm` with queue timestamps, counters, pids, and spare fields, with 32-bit/64-bit time-field layout differences.

## Control Flow
Copied between kernel and userspace by message-queue syscalls; no local executable control flow exists.

## Dependencies
Depends on `<asm/ipcbuf.h>`.

## Integration Points
Used by SPARC SysV message-queue interfaces and any libc wrappers around `msgctl`/related syscalls.

## Risks
ABI-sensitive time and padding layout, especially for 32-bit compatibility. The header intentionally carries high/low timestamp halves on non-64-bit builds.

## Test/Build Signals
Build signal is consistent structure layout during UAPI compilation.
