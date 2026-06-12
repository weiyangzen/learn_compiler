# Research: sources/linux/arch/powerpc/include/asm/compat.h

## Purpose
Defines PowerPC 32-bit compatibility ABI types and layouts used when a kernel serves compat syscalls or compat stat/ipc structures.

## Important APIs/data structures
The file defines `compat_ipc_pid_t`, `compat_nlink_t`, `struct compat_stat`, `struct compat_ipc64_perm`, `struct compat_semid64_ds`, `struct compat_msqid64_ds`, `struct compat_shmid64_ds`, `COMPAT_UTS_MACHINE`, and `is_compat_task()`.

## Control flow
There is almost no runtime logic. Callers branch on `is_compat_task()`, then marshal data using the compat structs whose field order and width must match userspace ABI expectations.

## Dependencies
Depends on `linux/types.h`, `linux/sched.h`, and `asm-generic/compat.h`. Endianness determines whether `COMPAT_UTS_MACHINE` is `"ppc"` or `"ppcle"`.

## Integration points
Used by compat syscall handlers, stat translation paths, and IPC code serving 32-bit processes on PowerPC kernels.

## Risks
These structs are ABI-critical. Any field-size or padding drift would break userspace compatibility. The split high/low time fields in IPC structs are especially easy to mishandle.

## Test/build signals
Build signals are successful compilation of compat syscall code. Runtime confidence comes from 32-bit userspace tests exercising `stat`, SysV IPC, and uname behavior on 64-bit kernels.
