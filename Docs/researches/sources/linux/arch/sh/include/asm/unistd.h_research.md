# Research: sources/linux/arch/sh/include/asm/unistd.h

## Purpose
Publishes the SH syscall-number include chain and architecture-specific syscall feature macros.

## Important APIs/Data Structures
- Important macros and constants include `NR_syscalls`, `__ARCH_BROKEN_SYS_CLONE3`.
- Direct include dependencies visible in the file are `<asm/unistd_32.h>`, `<uapi/asm/unistd.h>`.

## Control Flow
- There is no standalone runtime body here; consumers incorporate the definitions inline or at compile time.

## Dependencies
- Direct include dependencies are `<asm/unistd_32.h>`, `<uapi/asm/unistd.h>`.

## Integration Points
- This header is part of the public SH architecture include surface that generic kernel subsystems reach once the SH port is enabled.
- The syscall entry, tracing, seccomp, and restart paths consult these accessors and declarations while decoding `pt_regs`.

## Risks
- Syscall register accessor bugs can misreport arguments, return values, or restart state to tracing and seccomp code.

## Test/Build Signals
- Compile-time consumers should resolve exported constants such as `NR_syscalls`, `__ARCH_BROKEN_SYS_CLONE3` without falling back to generic definitions.
- File shape signal: this header is 33 lines long, so unusually large diffs here are likely to affect multiple call sites or compile-time consumers.
