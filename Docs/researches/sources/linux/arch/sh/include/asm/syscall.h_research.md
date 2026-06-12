# Research: sources/linux/arch/sh/include/asm/syscall.h

## Purpose
Provides SH syscall register accessors and wrappers that connect `pt_regs` to generic syscall tracing and restart logic.

## Important APIs/Data Structures
- Important macros and constants include `__ASM_SH_SYSCALL_H`.
- Direct include dependencies visible in the file are `<asm/syscall_32.h>`.

## Control Flow
- There is no standalone runtime body here; consumers incorporate the definitions inline or at compile time.

## Dependencies
- Direct include dependencies are `<asm/syscall_32.h>`.

## Integration Points
- This header is part of the public SH architecture include surface that generic kernel subsystems reach once the SH port is enabled.
- The syscall entry, tracing, seccomp, and restart paths consult these accessors and declarations while decoding `pt_regs`.

## Risks
- Syscall register accessor bugs can misreport arguments, return values, or restart state to tracing and seccomp code.

## Test/Build Signals
- Compile-time consumers should resolve exported constants such as `__ASM_SH_SYSCALL_H` without falling back to generic definitions.
- File shape signal: this header is 9 lines long, so unusually large diffs here are likely to affect multiple call sites or compile-time consumers.
