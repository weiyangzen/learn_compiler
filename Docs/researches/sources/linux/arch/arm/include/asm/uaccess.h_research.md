# Research: sources/linux/arch/arm/include/asm/uaccess.h

## Purpose
This header defines ARM architecture support for `uaccess`. In this slice it acts as a contract file: it groups ARM-specific constants, inline helpers, declarations, or lightweight data-structure definitions that other ARM code includes to implement the subsystem.

## Important APIs/Data Structures
Important interfaces declared or encoded here include `domain_val`, `set_domain`, `cpu_set_ttbcr`, `isb`, `__get_user_bad`, `__put_user_bad`, `csdb`, `__get_user_1`, `__get_user_2`, `__get_user_4`. Compile-time constants/macros such as `_ASMARM_UACCESS_H`, `__inttype`, `uaccess_mask_range_ptr`, `__get_user_x`, `__get_user_x_32t`, `__get_user_x_64t`, `__get_user_check`, `get_user`, `__put_user_check`, `__get_user` and any additional labels or exports none in this file are the main data-bearing surface from this file.

## Control Flow
Control flow here is mostly inlined or delegated. Callers include this header and then branch through helpers such as `domain_val`, `set_domain`, `cpu_set_ttbcr`, `isb`, `__get_user_bad`, `__put_user_bad`, `csdb`, `__get_user_1`; compile-time conditionals `#ifndef _ASMARM_UACCESS_H`, `#if defined(CONFIG_CPU_SW_DOMAIN_PAN)`, `#elif defined(CONFIG_CPU_TTBR0_PAN)`, `#ifdef CONFIG_MMU`, `#ifdef __ARMEB__`, `#ifdef CONFIG_CPU_SPECTRE`, `#if __LINUX_ARM_ARCH__ >= 6`, `#ifndef __ARMEB__` choose alternative definitions for CPU class, MMU state, SMP state, or ABI mode.

## Dependencies
Direct header dependencies are `<linux/kernel.h>`, `<linux/string.h>`, `<asm/page.h>`, `<asm/domain.h>`, `<linux/unaligned.h>`, `<asm/unified.h>`, `<asm/pgtable.h>`, `<asm/proc-fns.h>`, `<asm/compiler.h>`, `<asm/extable.h>`. Preprocessor conditions `#ifndef _ASMARM_UACCESS_H`, `#if defined(CONFIG_CPU_SW_DOMAIN_PAN)`, `#elif defined(CONFIG_CPU_TTBR0_PAN)`, `#ifdef CONFIG_MMU`, `#ifdef __ARMEB__`, `#ifdef CONFIG_CPU_SPECTRE`, `#if __LINUX_ARM_ARCH__ >= 6`, `#ifndef __ARMEB__` show additional build-time dependencies on configuration or architecture mode.

## Integration Points
This file integrates with the rest of ARM support by providing interfaces like `domain_val`, `set_domain`, `cpu_set_ttbcr`, `isb`, `__get_user_bad`, `__put_user_bad`, `csdb`, `__get_user_1` and compile-time constants included by other source files. Its impact is usually architectural rather than standalone: the downstream behavior shows up where higher-level MM, trap, SMP, signal, VFP, or vDSO code expands it.

## Risks
Key risks here come from architecture-specific constants and inline behavior. Changes to `_ASMARM_UACCESS_H`, `__inttype`, `uaccess_mask_range_ptr`, `__get_user_x`, `__get_user_x_32t`, `__get_user_x_64t`, `__get_user_check`, `get_user` or `domain_val`, `set_domain`, `cpu_set_ttbcr`, `isb`, `__get_user_bad`, `__put_user_bad`, `csdb`, `__get_user_1` can cause subtle ABI, MMU, trap, or CPU-mode regressions, and preprocessor gating via `#ifndef _ASMARM_UACCESS_H`, `#if defined(CONFIG_CPU_SW_DOMAIN_PAN)`, `#elif defined(CONFIG_CPU_TTBR0_PAN)`, `#ifdef CONFIG_MMU`, `#ifdef __ARMEB__`, `#ifdef CONFIG_CPU_SPECTRE`, `#if __LINUX_ARM_ARCH__ >= 6`, `#ifndef __ARMEB__` increases the chance that rare configurations behave differently from the common build.

## Test/Build Signals
Test and build coverage is mostly indirect: this file is validated when dependent ARM code compiles and when runtime paths using `_ASMARM_UACCESS_H`, `__inttype`, `uaccess_mask_range_ptr`, `__get_user_x`, `__get_user_x_32t`, `__get_user_x_64t`, `__get_user_check`, `get_user` behave correctly under the relevant configuration matrix. Sparse coverage is likely for rarely enabled conditional branches.
