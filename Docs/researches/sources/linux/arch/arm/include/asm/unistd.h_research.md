# Research: sources/linux/arch/arm/include/asm/unistd.h

## Purpose
This header defines ARM architecture support for `unistd`. In this slice it acts as a contract file: it groups ARM-specific constants, inline helpers, declarations, or lightweight data-structure definitions that other ARM code includes to implement the subsystem.

## Important APIs/Data Structures
Important interfaces declared or encoded here include `__ASM_ARM_UNISTD_H`, `__ARCH_WANT_NEW_STAT`, `__ARCH_WANT_STAT64`, `__ARCH_WANT_SYS_GETHOSTNAME`, `__ARCH_WANT_SYS_PAUSE`, `__ARCH_WANT_SYS_GETPGRP`, `__ARCH_WANT_SYS_NICE`, `__ARCH_WANT_SYS_SIGPENDING`, `__ARCH_WANT_SYS_SIGPROCMASK`, `__ARCH_WANT_SYS_OLD_MMAP`. Compile-time constants/macros such as `__ASM_ARM_UNISTD_H`, `__ARCH_WANT_NEW_STAT`, `__ARCH_WANT_STAT64`, `__ARCH_WANT_SYS_GETHOSTNAME`, `__ARCH_WANT_SYS_PAUSE`, `__ARCH_WANT_SYS_GETPGRP`, `__ARCH_WANT_SYS_NICE`, `__ARCH_WANT_SYS_SIGPENDING`, `__ARCH_WANT_SYS_SIGPROCMASK`, `__ARCH_WANT_SYS_OLD_MMAP` and any additional labels or exports none in this file are the main data-bearing surface from this file.

## Control Flow
This file is mainly declarative. The only local control structure is preprocessor branching through `#ifndef __ASM_ARM_UNISTD_H`, `#if !defined(CONFIG_AEABI) || defined(CONFIG_OABI_COMPAT)`, `#ifdef __ARM_EABI__`, and downstream runtime flow is determined by whatever code expands these constants or macros.

## Dependencies
Direct header dependencies are `<uapi/asm/unistd.h>`, `<asm/unistd-nr.h>`. Preprocessor conditions `#ifndef __ASM_ARM_UNISTD_H`, `#if !defined(CONFIG_AEABI) || defined(CONFIG_OABI_COMPAT)`, `#ifdef __ARM_EABI__` show additional build-time dependencies on configuration or architecture mode.

## Integration Points
This file integrates with the rest of ARM support by providing interfaces like none in this file and compile-time constants included by other source files. Its impact is usually architectural rather than standalone: the downstream behavior shows up where higher-level MM, trap, SMP, signal, VFP, or vDSO code expands it.

## Risks
Key risks here come from architecture-specific constants and inline behavior. Changes to `__ASM_ARM_UNISTD_H`, `__ARCH_WANT_NEW_STAT`, `__ARCH_WANT_STAT64`, `__ARCH_WANT_SYS_GETHOSTNAME`, `__ARCH_WANT_SYS_PAUSE`, `__ARCH_WANT_SYS_GETPGRP`, `__ARCH_WANT_SYS_NICE`, `__ARCH_WANT_SYS_SIGPENDING` or none in this file can cause subtle ABI, MMU, trap, or CPU-mode regressions, and preprocessor gating via `#ifndef __ASM_ARM_UNISTD_H`, `#if !defined(CONFIG_AEABI) || defined(CONFIG_OABI_COMPAT)`, `#ifdef __ARM_EABI__` increases the chance that rare configurations behave differently from the common build.

## Test/Build Signals
Test and build coverage is mostly indirect: this file is validated when dependent ARM code compiles and when runtime paths using `__ASM_ARM_UNISTD_H`, `__ARCH_WANT_NEW_STAT`, `__ARCH_WANT_STAT64`, `__ARCH_WANT_SYS_GETHOSTNAME`, `__ARCH_WANT_SYS_PAUSE`, `__ARCH_WANT_SYS_GETPGRP`, `__ARCH_WANT_SYS_NICE`, `__ARCH_WANT_SYS_SIGPENDING` behave correctly under the relevant configuration matrix. Sparse coverage is likely for rarely enabled conditional branches.
