# Research: sources/linux/arch/arm/include/asm/thread_info.h

## Purpose
This header defines ARM architecture support for `thread_info`. In this slice it acts as a contract file: it groups ARM-specific constants, inline helpers, declarations, or lightweight data-structure definitions that other ARM code includes to implement the subsystem.

## Important APIs/Data Structures
Important interfaces declared or encoded here include `DECLARE_PER_CPU`, `iwmmxt_task_disable`, `iwmmxt_task_copy`, `iwmmxt_task_restore`, `iwmmxt_task_release`, `iwmmxt_task_switch`, `iwmmxt_undef_handler`, `register_undef_hook`, `vfp_sync_hwstate`, `vfp_flush_hwstate`. Compile-time constants/macros such as `__ASM_ARM_THREAD_INFO_H`, `THREAD_SIZE_ORDER`, `THREAD_SIZE`, `THREAD_START_SP`, `THREAD_ALIGN`, `OVERFLOW_STACK_SIZE`, `INIT_THREAD_INFO`, `thread_saved_pc`, `thread_saved_sp`, `thread_saved_fp` and any additional labels or exports none in this file are the main data-bearing surface from this file.

## Control Flow
Control flow here is mostly inlined or delegated. Callers include this header and then branch through helpers such as `DECLARE_PER_CPU`, `iwmmxt_task_disable`, `iwmmxt_task_copy`, `iwmmxt_task_restore`, `iwmmxt_task_release`, `iwmmxt_task_switch`, `iwmmxt_undef_handler`, `register_undef_hook`; compile-time conditionals `#ifndef __ASM_ARM_THREAD_INFO_H`, `#ifdef __KERNEL__`, `#ifdef CONFIG_KASAN`, `#ifdef CONFIG_VMAP_STACK`, `#ifndef __ASSEMBLY__`, `#ifdef CONFIG_ARM_THUMBEE`, `#ifndef CONFIG_THUMB2_KERNEL` choose alternative definitions for CPU class, MMU state, SMP state, or ABI mode.

## Dependencies
Direct header dependencies are `<linux/compiler.h>`, `<asm/fpstate.h>`, `<asm/page.h>`, `<asm/types.h>`, `<asm/traps.h>`. Preprocessor conditions `#ifndef __ASM_ARM_THREAD_INFO_H`, `#ifdef __KERNEL__`, `#ifdef CONFIG_KASAN`, `#ifdef CONFIG_VMAP_STACK`, `#ifndef __ASSEMBLY__`, `#ifdef CONFIG_ARM_THUMBEE`, `#ifndef CONFIG_THUMB2_KERNEL` show additional build-time dependencies on configuration or architecture mode.

## Integration Points
This file integrates with the rest of ARM support by providing interfaces like `DECLARE_PER_CPU`, `iwmmxt_task_disable`, `iwmmxt_task_copy`, `iwmmxt_task_restore`, `iwmmxt_task_release`, `iwmmxt_task_switch`, `iwmmxt_undef_handler`, `register_undef_hook` and compile-time constants included by other source files. Its impact is usually architectural rather than standalone: the downstream behavior shows up where higher-level MM, trap, SMP, signal, VFP, or vDSO code expands it.

## Risks
Key risks here come from architecture-specific constants and inline behavior. Changes to `__ASM_ARM_THREAD_INFO_H`, `THREAD_SIZE_ORDER`, `THREAD_SIZE`, `THREAD_START_SP`, `THREAD_ALIGN`, `OVERFLOW_STACK_SIZE`, `INIT_THREAD_INFO`, `thread_saved_pc` or `DECLARE_PER_CPU`, `iwmmxt_task_disable`, `iwmmxt_task_copy`, `iwmmxt_task_restore`, `iwmmxt_task_release`, `iwmmxt_task_switch`, `iwmmxt_undef_handler`, `register_undef_hook` can cause subtle ABI, MMU, trap, or CPU-mode regressions, and preprocessor gating via `#ifndef __ASM_ARM_THREAD_INFO_H`, `#ifdef __KERNEL__`, `#ifdef CONFIG_KASAN`, `#ifdef CONFIG_VMAP_STACK`, `#ifndef __ASSEMBLY__`, `#ifdef CONFIG_ARM_THUMBEE`, `#ifndef CONFIG_THUMB2_KERNEL` increases the chance that rare configurations behave differently from the common build.

## Test/Build Signals
Test and build coverage is mostly indirect: this file is validated when dependent ARM code compiles and when runtime paths using `__ASM_ARM_THREAD_INFO_H`, `THREAD_SIZE_ORDER`, `THREAD_SIZE`, `THREAD_START_SP`, `THREAD_ALIGN`, `OVERFLOW_STACK_SIZE`, `INIT_THREAD_INFO`, `thread_saved_pc` behave correctly under the relevant configuration matrix. Sparse coverage is likely for rarely enabled conditional branches.
