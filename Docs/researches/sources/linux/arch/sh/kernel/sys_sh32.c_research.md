# Research: sources/linux/arch/sh/kernel/sys_sh32.c

## Purpose
Additional 32-bit SH syscall wrappers that adapt register/argument layout to generic kernel helpers.

## Important APIs/Data Structures
- Key functions: `sys_sh_pipe()`, `sys_pread_wrapper()`, `sys_pwrite_wrapper()`, `sys_fadvise64_64_wrapper()`, `SYSCALL_DEFINE6()`
- Syscall-facing entry points: `sys_sh_pipe()`, `sys_pread_wrapper()`, `sys_pwrite_wrapper()`, `sys_fadvise64_64_wrapper()`, `SYSCALL_DEFINE6(sh_sync_file_range6, int, fd, SC_ARG64(offset`

## Control Flow
sys_sh_pipe() returns one pipe fd in r0 and the second in r1 to match the historical ABI. The pread/pwrite/fadvise wrappers repack split 64-bit arguments, and sh_sync_file_range6 swaps argument order before calling ksys_sync_file_range().

## Dependencies
- Included headers indicate dependencies on `linux/errno.h`, `linux/sched.h`, `linux/sched/task_stack.h`, `linux/mm.h`, `linux/smp.h`, `linux/sem.h`, `linux/msg.h`, `linux/shm.h`, `linux/stat.h`, `linux/syscalls.h`.

## Integration Points
Works with the 32-bit syscall table and the pt_regs layout used on SH syscall entry. These wrappers preserve historical userspace ABI while letting the kernel use common helper implementations internally.

## Risks
Argument packing bugs surface as subtle userspace ABI breakage, especially on endianness-sensitive 64-bit argument pairs.

## Test/Build Signals
- Build signals are successful compilation of the SYSCALL_DEFINE6 wrapper and syscall glue. Runtime signals are correct pipe, pread/pwrite, fadvise64_64, and sync_file_range behavior from 32-bit userspace.
