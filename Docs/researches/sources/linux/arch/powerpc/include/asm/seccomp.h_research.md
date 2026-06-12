# Research: sources/linux/arch/powerpc/include/asm/seccomp.h

## Purpose
PowerPC seccomp audit-architecture definitions and syscall-number mappings for native and compat tasks.

## Important APIs/Data Structures
Important compile-time constants/macros include `_ASM_POWERPC_SECCOMP_H`, `__NR_seccomp_sigreturn_32`, `__SECCOMP_ARCH_LE`, `__SECCOMP_ARCH_LE_NAME`, `SECCOMP_ARCH_NATIVE`, `SECCOMP_ARCH_NATIVE_NR`, `SECCOMP_ARCH_NATIVE_NAME`, `SECCOMP_ARCH_COMPAT`. Its direct include surface ties it to `linux/unistd.h`, `asm-generic/seccomp.h`.

## Control Flow
This header is primarily declarative, so it influences control flow by constraining how callers encode state, choose architecture branches, and sequence follow-on low-level operations.

## Dependencies
Direct include dependencies are `linux/unistd.h`, `asm-generic/seccomp.h`. Conditional compilation is visibly shaped by `CONFIG_PPC64`, `CONFIG_COMPAT`.

## Integration Points
The header integrates through the architecture subsystems that include it for constants, inline helpers, or ABI layout rather than through a standalone implementation file.

## Risks
Because this is a low-level architecture header, small declaration mistakes can miscompile distant consumers or break runtime behavior far from the edit site.

## Test/Build Signals
The first build signal is whether the relevant configuration gates become active: `CONFIG_PPC64`, `CONFIG_COMPAT`. Because the file is macro-heavy, breakage often appears first as compile-time constant mismatches or preprocessor-driven build failures rather than linker errors.
