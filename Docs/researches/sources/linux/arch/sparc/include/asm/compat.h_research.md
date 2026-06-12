# Research: sources/linux/arch/sparc/include/asm/compat.h

## Purpose
This header publishes SPARC-facing constants, inline helpers, types, or include dispatch needed by other architecture code. The file itself describes the focus as: ifndef _ASM_SPARC64_COMPAT_H.

## Important APIs And Data Structures
Primary callable symbols include `is_compat_task()`, `in_compat_syscall()`. Externally declared helpers or entry points include `test_thread_flag()`. Named data structures exposed or defined here include `struct compat_stat`, `struct compat_stat64`, `struct compat_ipc64_perm`, `struct compat_semid64_ds`, `struct compat_msqid64_ds`, `struct compat_shmid64_ds`. Important macros/constants include `_ASM_SPARC64_COMPAT_H`, `compat_mode_t`, `__compat_uid_t`, `compat_dev_t`, `compat_ipc_pid_t`, `compat_ipc64_perm`, `COMPAT_RLIM_INFINITY`, `COMPAT_UTS_MACHINE`, plus 2 more macros.

## Control Flow
This header has no runtime control path by itself; its effect comes from preprocessor selection and inline expansion at inclusion sites. Conditional compilation selects different definitions for 32-bit versus 64-bit or feature-enabled builds. Inline helpers compile into callers directly, so their control flow is inherited by the code that includes this header.

## Dependencies
Direct include dependencies: `linux/types.h`, `asm-generic/compat.h`.

## Integration Points
Integration happens through inclusion: architecture C or assembly files pull these declarations to compile against the right SPARC ABI, CPU model, or memory-ordering behavior. Any `extern` declarations here also bind the header to out-of-line architecture code that must provide matching definitions.

## Risks
Header-level mistakes fan out widely because many translation units may inline or compile against these definitions. Conditional selection must stay consistent with the active architecture mode or callers can compile against the wrong implementation contract.

## Test/Build Signals
This header is validated indirectly by successful preprocessing, compilation, and the runtime correctness of code paths that inline or depend on its definitions.
