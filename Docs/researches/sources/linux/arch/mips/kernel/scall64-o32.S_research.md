# Research: sources/linux/arch/mips/kernel/scall64-o32.S

## Purpose
This file implements the o32 compatibility syscall entry path on 64-bit MIPS kernels, including translation from o32 userspace calling conventions to the kernel’s 64-bit calling convention.

## Important APIs/data structures
- Entry points `handle_sys` and `sys32_syscall`.
- Exported compat syscall table `sys32_call_table` from `syscall_table_o32.h`.
- Saved-frame fields for syscall number, arguments, result, and error flag.

## Control flow
The handler saves a trap frame, advances EPC, validates that the number is in the o32 range, explicitly clears upper halves of the first four arguments, saves `a3` for restart handling, fetches additional user-stack arguments 5-8 with exception-table fallback, resolves indirect `syscall()` numbering, stores the syscall number in thread info, optionally enters the tracing path, dispatches through the compat table, and writes the result or negated errno plus `a3` error flag back into the frame. Unknown compat numbers chain to `handle_sysn32` or `handle_sys64`. `sys32_syscall` implements the compat indirect syscall helper by shifting argument registers and tail-calling the selected syscall.

## Dependencies
The file depends on the 64-bit saved-frame layout, o32 syscall numbering, the generated compat syscall table, and the common trace/exit helpers. It also relies on sign-extension behavior being suppressed for o32 argument registers.

## Integration points
It is the ABI translation layer for 32-bit o32 user programs running on a 64-bit kernel. It connects compat tasks to the same ptrace, seccomp, audit, and syscall-exit machinery used by native tasks.

## Risks
This path is especially fragile because it combines ABI translation, user-stack argument fetches, and compat chaining. Any mistake in zero-extending arguments or in the fallback chain to n32/n64 handlers would break compat syscalls in ways user space would observe immediately.

## Test/build signals
Build signals are correct assembly with the generated o32 compat table. Runtime validation includes basic o32 process syscalls, indirect `syscall()` behavior, six-plus-argument syscalls, tracing stops, and clean fallback for non-o32 syscall numbers.
