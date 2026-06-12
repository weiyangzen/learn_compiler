# Research: sources/linux/arch/arm/include/uapi/asm/unistd.h

## Purpose
This UAPI file defines part of the user/kernel ABI surface for 32-bit ARM. Its purpose is to keep architecture-specific constants, structures, or include-selection rules stable for userspace-facing code, so the header matters as a contract as much as an implementation detail.

## Important APIs/Data Structures
Important ABI elements here are `_UAPI__ASM_ARM_UNISTD_H`, `__NR_OABI_SYSCALL_BASE`, `__NR_SYSCALL_MASK`, `__NR_SYSCALL_BASE`, `__NR_sync_file_range2`, `__ARM_NR_BASE`, `__ARM_NR_breakpoint`, `__ARM_NR_cacheflush`, `__ARM_NR_usr26`, `__ARM_NR_usr32`. When structures or helpers are present, declarations such as none in this file define how userspace and kernel code agree on layout or numbering.

## Control Flow
This file is mostly declarative. Control flow is limited to preprocessor selection of constants or forwarded headers, which in turn steers how userspace and kernel code compile ABI-sensitive paths.

## Dependencies
Direct header dependencies are `<asm/unistd-eabi.h>`, `<asm/unistd-oabi.h>`. Preprocessor conditions `#ifndef _UAPI__ASM_ARM_UNISTD_H`, `#if defined(__thumb__) || defined(__ARM_EABI__)` show additional build-time dependencies on configuration or architecture mode.

## Integration Points
Integration happens at the user/kernel boundary. libc, toolchains, tracing tools, debuggers, and architecture-aware applications compile against these constants or structures, while kernel compat paths must preserve the same layout and numbering.

## Risks
UAPI changes are high-risk because they are externally visible. Renumbering constants, changing structure packing, or tightening include behavior can break existing userspace builds or runtime compatibility in ways that are not caught by normal kernel-only tests.

## Test/Build Signals
Signals are mostly compile-time and compatibility-oriented: exported headers must preprocess cleanly in userspace and keep stable numeric/layout definitions. Cross-builds, libc header consumers, ptrace tooling, and syscall-number checks are the practical verification surface.
