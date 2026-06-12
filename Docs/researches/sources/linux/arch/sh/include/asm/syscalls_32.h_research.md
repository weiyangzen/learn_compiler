# Research: sources/linux/arch/sh/include/asm/syscalls_32.h

## Purpose
Declares the SH32 syscall implementation set and compat-visible entry points.

## Important APIs/Data Structures
- Primary callable routines include `sys_sigreturn`, `sys_rt_sigreturn`, `sys_sh_pipe`, `do_syscall_trace_leave`, `sys_pread_wrapper`, `sys_pwrite_wrapper`, `sys_fadvise64_64_wrapper`, `do_notify_resume`.
- Important macros and constants include `__ASM_SH_SYSCALLS_32_H`.
- Direct include dependencies visible in the file are `<linux/compiler.h>`, `<linux/linkage.h>`, `<linux/types.h>`.

## Control Flow
- The file's executable flow is concentrated in `sys_sigreturn`, `sys_rt_sigreturn`, `sys_sh_pipe`, `do_syscall_trace_leave`, `sys_pread_wrapper`, `sys_pwrite_wrapper`, ..., which are the main entry points other SH code reaches.

## Dependencies
- Direct include dependencies are `<linux/compiler.h>`, `<linux/linkage.h>`, `<linux/types.h>`.

## Integration Points
- This header is part of the public SH architecture include surface that generic kernel subsystems reach once the SH port is enabled.
- The syscall entry, tracing, seccomp, and restart paths consult these accessors and declarations while decoding `pt_regs`.

## Risks
- Syscall register accessor bugs can misreport arguments, return values, or restart state to tracing and seccomp code.

## Test/Build Signals
- Build validation includes successful compilation and linkage of entry points such as `sys_sigreturn`, `sys_rt_sigreturn`, `sys_sh_pipe`, `do_syscall_trace_leave`, `sys_pread_wrapper`, `sys_pwrite_wrapper`, ....
- File shape signal: this header is 27 lines long, so unusually large diffs here are likely to affect multiple call sites or compile-time consumers.
