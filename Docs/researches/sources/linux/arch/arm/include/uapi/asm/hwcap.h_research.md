# Research: sources/linux/arch/arm/include/uapi/asm/hwcap.h

## Purpose
This UAPI file defines part of the user/kernel ABI surface for 32-bit ARM. Its purpose is to keep architecture-specific constants, structures, or include-selection rules stable for userspace-facing code, so the header matters as a contract as much as an implementation detail.

## Important APIs/Data Structures
Important ABI elements here are `_UAPI__ASMARM_HWCAP_H`, `HWCAP_SWP`, `HWCAP_HALF`, `HWCAP_THUMB`, `HWCAP_26BIT`, `HWCAP_FAST_MULT`, `HWCAP_FPA`, `HWCAP_VFP`, `HWCAP_EDSP`, `HWCAP_JAVA`. When structures or helpers are present, declarations such as none in this file define how userspace and kernel code agree on layout or numbering.

## Control Flow
This file is mostly declarative. Control flow is limited to preprocessor selection of constants or forwarded headers, which in turn steers how userspace and kernel code compile ABI-sensitive paths.

## Dependencies
This file has no explicit `#include` list in the local source, so its dependencies are mainly the assembler/C context that includes it plus preprocessor gates `#ifndef _UAPI__ASMARM_HWCAP_H`.

## Integration Points
Integration happens at the user/kernel boundary. libc, toolchains, tracing tools, debuggers, and architecture-aware applications compile against these constants or structures, while kernel compat paths must preserve the same layout and numbering.

## Risks
UAPI changes are high-risk because they are externally visible. Renumbering constants, changing structure packing, or tightening include behavior can break existing userspace builds or runtime compatibility in ways that are not caught by normal kernel-only tests.

## Test/Build Signals
Signals are mostly compile-time and compatibility-oriented: exported headers must preprocess cleanly in userspace and keep stable numeric/layout definitions. Cross-builds, libc header consumers, ptrace tooling, and syscall-number checks are the practical verification surface.
