# Research: sources/linux/arch/mips/include/asm/unistd.h

## Purpose
Defines the MIPS syscall-number namespace glue across O32, N32, and N64 ABIs and advertises legacy syscall expectations to generic code. It centralizes the ABI base numbers and `__ARCH_WANT_*` feature selections.

## Important APIs/Data Structures
Prominent macros/constants: `__NR_N32_Linux`, `__NR_64_Linux`, `__NR_O32_Linux`, `NR_syscalls`, `__ARCH_WANT_NEW_STAT`, `__ARCH_WANT_OLD_READDIR`, `__ARCH_WANT_SYS_ALARM`, `__ARCH_WANT_SYS_GETHOSTNAME`, `__ARCH_WANT_SYS_IPC`, `__ARCH_WANT_SYS_PAUSE`, `__ARCH_WANT_SYS_UTIME`, `__ARCH_WANT_SYS_UTIME32`.

## Control Flow
Compile-time control dominates. ABI-specific include files provide the number tables, while feature macros steer generic syscall compatibility code toward the older interfaces MIPS still exposes.

## Dependencies
Direct dependencies: `uapi/asm/unistd.h`, `asm/unistd_nr_n32.h`, `asm/unistd_nr_n64.h`, `asm/unistd_nr_o32.h`. These includes show whether the header is binding to generic kernel helpers, other MIPS arch contracts, or exported uapi definitions.

## Integration Points
Used by syscall tables, tracing code, and generic kernel syscall infrastructure that checks `NR_syscalls` and `__ARCH_WANT_*` selections.

## Risks
Syscall-number and feature-flag drift is ABI breaking and affects both kernel internals and userspace expectations.

## Test/Build Signals
Build behavior depends on `CONFIG_MIPS32_N32`, `CONFIG_64BIT`, `CONFIG_32BIT`, `CONFIG_MIPS32_O32`. The file is mostly compile-time metadata or macro glue, so validation comes more from successful inclusion and downstream use than from direct unit-style execution.
