# Research: sources/linux/arch/x86/include/asm/seccomp.h

## Purpose
Provides a declaration-heavy architecture header for architecture-specific x86 declarations. It centralizes declarations used by nearby x86 code so implementation files can share a stable contract without duplicating low-level constants or prototypes.

## Important APIs/Data Structures
- Notable macros/constants: `_ASM_X86_SECCOMP_H`, `__NR_seccomp_sigreturn`, `__NR_seccomp_read_32`, `__NR_seccomp_write_32`, `__NR_seccomp_exit_32`, `__NR_seccomp_sigreturn_32`, `SECCOMP_ARCH_NATIVE`, `SECCOMP_ARCH_NATIVE_NR`, `SECCOMP_ARCH_NATIVE_NAME`, `SECCOMP_ARCH_COMPAT`, `SECCOMP_ARCH_COMPAT_NR`, `SECCOMP_ARCH_COMPAT_NAME`

## Control Flow
Macro definitions such as `_ASM_X86_SECCOMP_H`, `__NR_seccomp_sigreturn`, `__NR_seccomp_read_32`, `__NR_seccomp_write_32` steer compile-time selection, register layout, or instruction encoding before any runtime logic executes.

## Dependencies
- Includes: `asm/unistd.h`, `asm/unistd_32_ia32.h`, `asm-generic/seccomp.h`

## Integration Points
- Specializes generic kernel infrastructure by layering x86-specific constants or inline behavior on top of `asm-generic` primitives.

## Risks
- This header carries many compile-time knobs, so small macro edits can produce broad behavioral changes without a single obvious call site.

## Test/Build Signals
- Basic signal: the header must preprocess and compile cleanly anywhere seccomp.h is included.
