# Research: sources/linux/arch/arm/include/asm/system_misc.h

## Purpose
This header defines ARM architecture support for `system_misc`. In this slice it acts as a contract file: it groups ARM-specific constants, inline helpers, declarations, or lightweight data-structure definitions that other ARM code includes to implement the subsystem.

## Important APIs/Data Structures
Important interfaces declared or encoded here include `cpu_init`, `soft_restart`, `DECLARE_PER_CPU`, `smp_processor_id`, `fn`. Compile-time constants/macros such as `__ASM_ARM_SYSTEM_MISC_H`, `harden_branch_predictor`, `UDBG_UNDEFINED`, `UDBG_SYSCALL`, `UDBG_BADABORT`, `UDBG_SEGV`, `UDBG_BUS` and any additional labels or exports none in this file are the main data-bearing surface from this file.

## Control Flow
Control flow here is mostly inlined or delegated. Callers include this header and then branch through helpers such as `cpu_init`, `soft_restart`, `DECLARE_PER_CPU`, `smp_processor_id`, `fn`; compile-time conditionals `#ifndef __ASM_ARM_SYSTEM_MISC_H`, `#ifndef __ASSEMBLY__`, `#ifdef CONFIG_HARDEN_BRANCH_PREDICTOR` choose alternative definitions for CPU class, MMU state, SMP state, or ABI mode.

## Dependencies
Direct header dependencies are `<linux/compiler.h>`, `<linux/linkage.h>`, `<linux/irqflags.h>`, `<linux/reboot.h>`, `<linux/percpu.h>`. Preprocessor conditions `#ifndef __ASM_ARM_SYSTEM_MISC_H`, `#ifndef __ASSEMBLY__`, `#ifdef CONFIG_HARDEN_BRANCH_PREDICTOR` show additional build-time dependencies on configuration or architecture mode.

## Integration Points
This file integrates with the rest of ARM support by providing interfaces like `cpu_init`, `soft_restart`, `DECLARE_PER_CPU`, `smp_processor_id`, `fn` and compile-time constants included by other source files. Its impact is usually architectural rather than standalone: the downstream behavior shows up where higher-level MM, trap, SMP, signal, VFP, or vDSO code expands it.

## Risks
Key risks here come from architecture-specific constants and inline behavior. Changes to `__ASM_ARM_SYSTEM_MISC_H`, `harden_branch_predictor`, `UDBG_UNDEFINED`, `UDBG_SYSCALL`, `UDBG_BADABORT`, `UDBG_SEGV`, `UDBG_BUS` or `cpu_init`, `soft_restart`, `DECLARE_PER_CPU`, `smp_processor_id`, `fn` can cause subtle ABI, MMU, trap, or CPU-mode regressions, and preprocessor gating via `#ifndef __ASM_ARM_SYSTEM_MISC_H`, `#ifndef __ASSEMBLY__`, `#ifdef CONFIG_HARDEN_BRANCH_PREDICTOR` increases the chance that rare configurations behave differently from the common build.

## Test/Build Signals
Test and build coverage is mostly indirect: this file is validated when dependent ARM code compiles and when runtime paths using `__ASM_ARM_SYSTEM_MISC_H`, `harden_branch_predictor`, `UDBG_UNDEFINED`, `UDBG_SYSCALL`, `UDBG_BADABORT`, `UDBG_SEGV`, `UDBG_BUS` behave correctly under the relevant configuration matrix. Sparse coverage is likely for rarely enabled conditional branches.
