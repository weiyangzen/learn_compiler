# Research: sources/linux/arch/sh/include/asm/seccomp.h

## Purpose
Provides the SH seccomp syscall number accessor and architecture tag used by the generic seccomp filter layer.

## Important APIs/Data Structures
- Important macros and constants include `__NR_seccomp_read`, `__NR_seccomp_write`, `__NR_seccomp_exit`, `__NR_seccomp_sigreturn`, `__SECCOMP_ARCH_LE`, `SECCOMP_ARCH_NATIVE`, `SECCOMP_ARCH_NATIVE_NR`, `SECCOMP_ARCH_NATIVE_NAME`.
- Direct include dependencies visible in the file are `<linux/unistd.h>`.

## Control Flow
- There is no standalone runtime body here; consumers incorporate the definitions inline or at compile time.

## Dependencies
- Direct include dependencies are `<linux/unistd.h>`.
- Compile-time behavior is gated by configuration symbols such as `CONFIG_CPU_LITTLE_ENDIAN`.

## Integration Points
- This header is part of the public SH architecture include surface that generic kernel subsystems reach once the SH port is enabled.
- The syscall entry, tracing, seccomp, and restart paths consult these accessors and declarations while decoding `pt_regs`.

## Risks
- Syscall register accessor bugs can misreport arguments, return values, or restart state to tracing and seccomp code.

## Test/Build Signals
- Compile-time consumers should resolve exported constants such as `__NR_seccomp_read`, `__NR_seccomp_write`, `__NR_seccomp_exit`, `__NR_seccomp_sigreturn`, `__SECCOMP_ARCH_LE`, `SECCOMP_ARCH_NATIVE`, ... without falling back to generic definitions.
- File shape signal: this header is 21 lines long, so unusually large diffs here are likely to affect multiple call sites or compile-time consumers.
