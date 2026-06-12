# Research: sources/linux/arch/sh/include/asm/syscall_32.h

## Purpose
Defines SH32-specific syscall argument, return-value, and number extraction helpers.

## Important APIs/Data Structures
- Primary callable routines include `syscall_set_nr`, `syscall_rollback`, `syscall_set_return_value`, `syscall_get_arguments`, `syscall_set_arguments`, `syscall_get_arch`.
- Important macros and constants include `__ASM_SH_SYSCALL_32_H`.
- Direct include dependencies visible in the file are `<uapi/linux/audit.h>`, `<linux/kernel.h>`, `<linux/sched.h>`, `<linux/err.h>`, `<asm/ptrace.h>`.

## Control Flow
- The file's executable flow is concentrated in `syscall_set_nr`, `syscall_rollback`, `syscall_set_return_value`, `syscall_get_arguments`, `syscall_set_arguments`, `syscall_get_arch`, which are the main entry points other SH code reaches.

## Dependencies
- Direct include dependencies are `<uapi/linux/audit.h>`, `<linux/kernel.h>`, `<linux/sched.h>`, `<linux/err.h>`, `<asm/ptrace.h>`.
- Compile-time behavior is gated by configuration symbols such as `CONFIG_CPU_LITTLE_ENDIAN`.

## Integration Points
- This header is part of the public SH architecture include surface that generic kernel subsystems reach once the SH port is enabled.
- The syscall entry, tracing, seccomp, and restart paths consult these accessors and declarations while decoding `pt_regs`.

## Risks
- Syscall register accessor bugs can misreport arguments, return values, or restart state to tracing and seccomp code.

## Test/Build Signals
- Build validation includes successful compilation and linkage of entry points such as `syscall_set_nr`, `syscall_rollback`, `syscall_set_return_value`, `syscall_get_arguments`, `syscall_set_arguments`, `syscall_get_arch`.
- File shape signal: this header is 93 lines long, so unusually large diffs here are likely to affect multiple call sites or compile-time consumers.
