# Research: sources/linux/arch/arm/include/uapi/asm/ptrace.h

## Purpose
This UAPI file defines part of the user/kernel ABI surface for 32-bit ARM. Its purpose is to keep architecture-specific constants, structures, or include-selection rules stable for userspace-facing code, so the header matters as a contract as much as an implementation detail.

## Important APIs/Data Structures
Important ABI elements here are `_UAPI__ASM_ARM_PTRACE_H`, `PTRACE_GETREGS`, `PTRACE_SETREGS`, `PTRACE_GETFPREGS`, `PTRACE_SETFPREGS`, `PTRACE_GETWMMXREGS`, `PTRACE_SETWMMXREGS`, `PTRACE_OLDSETOPTIONS`, `PTRACE_GET_THREAD_AREA`, `PTRACE_SET_SYSCALL`. When structures or helpers are present, declarations such as none in this file define how userspace and kernel code agree on layout or numbering.

## Control Flow
This file is mostly declarative. Control flow is limited to preprocessor selection of constants or forwarded headers, which in turn steers how userspace and kernel code compile ABI-sensitive paths.

## Dependencies
Direct header dependencies are `<asm/hwcap.h>`. Preprocessor conditions `#ifndef _UAPI__ASM_ARM_PTRACE_H`, `#if defined(__KERNEL__) && defined(CONFIG_CPU_V7M)`, `#ifndef __ASSEMBLY__`, `#ifndef __KERNEL__` show additional build-time dependencies on configuration or architecture mode.

## Integration Points
Integration happens at the user/kernel boundary. libc, toolchains, tracing tools, debuggers, and architecture-aware applications compile against these constants or structures, while kernel compat paths must preserve the same layout and numbering.

## Risks
UAPI changes are high-risk because they are externally visible. Renumbering constants, changing structure packing, or tightening include behavior can break existing userspace builds or runtime compatibility in ways that are not caught by normal kernel-only tests.

## Test/Build Signals
Signals are mostly compile-time and compatibility-oriented: exported headers must preprocess cleanly in userspace and keep stable numeric/layout definitions. Cross-builds, libc header consumers, ptrace tooling, and syscall-number checks are the practical verification surface.
