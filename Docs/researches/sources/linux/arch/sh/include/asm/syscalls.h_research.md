# Research: sources/linux/arch/sh/include/asm/syscalls.h

## Purpose
Declares architecture-specific syscall entry points exported from SH kernel code.

## Important APIs/Data Structures
- Primary callable routines include `sys_cacheflush`, `old_mmap`.
- Important macros and constants include `__ASM_SH_SYSCALLS_H`.
- Direct include dependencies visible in the file are `<asm/syscalls_32.h>`.

## Control Flow
- The file's executable flow is concentrated in `sys_cacheflush`, `old_mmap`, which are the main entry points other SH code reaches.

## Dependencies
- Direct include dependencies are `<asm/syscalls_32.h>`.

## Integration Points
- This header is part of the public SH architecture include surface that generic kernel subsystems reach once the SH port is enabled.
- The syscall entry, tracing, seccomp, and restart paths consult these accessors and declarations while decoding `pt_regs`.

## Risks
- Syscall register accessor bugs can misreport arguments, return values, or restart state to tracing and seccomp code.

## Test/Build Signals
- Build validation includes successful compilation and linkage of entry points such as `sys_cacheflush`, `old_mmap`.
- File shape signal: this header is 15 lines long, so unusually large diffs here are likely to affect multiple call sites or compile-time consumers.
