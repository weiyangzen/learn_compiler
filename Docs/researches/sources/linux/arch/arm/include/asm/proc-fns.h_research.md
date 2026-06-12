# Research: sources/linux/arch/arm/include/asm/proc-fns.h

## Purpose
This header defines ARM architecture support for `proc-fns`. In this slice it acts as a contract file: it groups ARM-specific constants, inline helpers, declarations, or lightweight data-structure definitions that other ARM code includes to implement the subsystem.

## Important APIs/Data Structures
Important interfaces declared or encoded here include `cpu_proc_init`, `cpu_proc_fin`, `cpu_do_idle`, `cpu_dcache_clean_area`, `cpu_do_switch_mm`, `cpu_set_pte_ext`, `cpu_reset`, `cpu_do_suspend`, `cpu_do_resume`, `cpu_resume`. Compile-time constants/macros such as `__ASM_PROCFNS_H`, `PROC_VTABLE`, `PROC_TABLE`, `cpu_proc_init`, `cpu_check_bugs`, `cpu_proc_fin`, `cpu_reset`, `cpu_do_idle`, `cpu_dcache_clean_area`, `cpu_set_pte_ext` and any additional labels or exports none in this file are the main data-bearing surface from this file.

## Control Flow
Control flow here is mostly inlined or delegated. Callers include this header and then branch through helpers such as `cpu_proc_init`, `cpu_proc_fin`, `cpu_do_idle`, `cpu_dcache_clean_area`, `cpu_do_switch_mm`, `cpu_set_pte_ext`, `cpu_reset`, `cpu_do_suspend`; compile-time conditionals `#ifndef __ASM_PROCFNS_H`, `#ifdef __KERNEL__`, `#ifndef __ASSEMBLY__`, `#ifdef CONFIG_ARM_LPAE`, `#ifndef MULTI_CPU`, `#if defined(CONFIG_BIG_LITTLE) && defined(CONFIG_HARDEN_BRANCH_PREDICTOR)`, `#ifdef CONFIG_MMU` choose alternative definitions for CPU class, MMU state, SMP state, or ABI mode.

## Dependencies
Direct header dependencies are `<asm/glue-proc.h>`, `<asm/page.h>`, `<linux/smp.h>`. Preprocessor conditions `#ifndef __ASM_PROCFNS_H`, `#ifdef __KERNEL__`, `#ifndef __ASSEMBLY__`, `#ifdef CONFIG_ARM_LPAE`, `#ifndef MULTI_CPU`, `#if defined(CONFIG_BIG_LITTLE) && defined(CONFIG_HARDEN_BRANCH_PREDICTOR)`, `#ifdef CONFIG_MMU` show additional build-time dependencies on configuration or architecture mode.

## Integration Points
This file integrates with the rest of ARM support by providing interfaces like `cpu_proc_init`, `cpu_proc_fin`, `cpu_do_idle`, `cpu_dcache_clean_area`, `cpu_do_switch_mm`, `cpu_set_pte_ext`, `cpu_reset`, `cpu_do_suspend` and compile-time constants included by other source files. Its impact is usually architectural rather than standalone: the downstream behavior shows up where higher-level MM, trap, SMP, signal, VFP, or vDSO code expands it.

## Risks
Key risks here come from architecture-specific constants and inline behavior. Changes to `__ASM_PROCFNS_H`, `PROC_VTABLE`, `PROC_TABLE`, `cpu_proc_init`, `cpu_check_bugs`, `cpu_proc_fin`, `cpu_reset`, `cpu_do_idle` or `cpu_proc_init`, `cpu_proc_fin`, `cpu_do_idle`, `cpu_dcache_clean_area`, `cpu_do_switch_mm`, `cpu_set_pte_ext`, `cpu_reset`, `cpu_do_suspend` can cause subtle ABI, MMU, trap, or CPU-mode regressions, and preprocessor gating via `#ifndef __ASM_PROCFNS_H`, `#ifdef __KERNEL__`, `#ifndef __ASSEMBLY__`, `#ifdef CONFIG_ARM_LPAE`, `#ifndef MULTI_CPU`, `#if defined(CONFIG_BIG_LITTLE) && defined(CONFIG_HARDEN_BRANCH_PREDICTOR)`, `#ifdef CONFIG_MMU` increases the chance that rare configurations behave differently from the common build.

## Test/Build Signals
Test and build coverage is mostly indirect: this file is validated when dependent ARM code compiles and when runtime paths using `__ASM_PROCFNS_H`, `PROC_VTABLE`, `PROC_TABLE`, `cpu_proc_init`, `cpu_check_bugs`, `cpu_proc_fin`, `cpu_reset`, `cpu_do_idle` behave correctly under the relevant configuration matrix. Sparse coverage is likely for rarely enabled conditional branches.
