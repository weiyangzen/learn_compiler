# Research: sources/linux/arch/arm/include/asm/smp_plat.h

## Purpose
This header defines ARM architecture support for `smp_plat`. In this slice it acts as a contract file: it groups ARM-specific constants, inline helpers, declarations, or lightweight data-structure definitions that other ARM code includes to implement the subsystem.

## Important APIs/Data Structures
Important interfaces declared or encoded here include `read_cpuid_part`, `platform_can_secondary_boot`, `platform_can_cpu_hotplug`, `platform_can_hotplug_cpu`. Compile-time constants/macros such as `__ASMARM_SMP_PLAT_H`, `tlb_ops_need_broadcast`, `cache_ops_need_broadcast`, `cpu_logical_map` and any additional labels or exports none in this file are the main data-bearing surface from this file.

## Control Flow
Control flow here is mostly inlined or delegated. Callers include this header and then branch through helpers such as `read_cpuid_part`, `platform_can_secondary_boot`, `platform_can_cpu_hotplug`, `platform_can_hotplug_cpu`; compile-time conditionals `#ifndef __ASMARM_SMP_PLAT_H`, `#ifndef CONFIG_SMP`, `#elif defined(CONFIG_SMP_ON_UP)`, `#ifndef CONFIG_MMU`, `#if !defined(CONFIG_SMP) || __LINUX_ARM_ARCH__ >= 7`, `#ifdef CONFIG_HOTPLUG_CPU` choose alternative definitions for CPU class, MMU state, SMP state, or ABI mode.

## Dependencies
Direct header dependencies are `<linux/cpumask.h>`, `<linux/err.h>`, `<asm/cpu.h>`, `<asm/cputype.h>`. Preprocessor conditions `#ifndef __ASMARM_SMP_PLAT_H`, `#ifndef CONFIG_SMP`, `#elif defined(CONFIG_SMP_ON_UP)`, `#ifndef CONFIG_MMU`, `#if !defined(CONFIG_SMP) || __LINUX_ARM_ARCH__ >= 7`, `#ifdef CONFIG_HOTPLUG_CPU` show additional build-time dependencies on configuration or architecture mode.

## Integration Points
This file integrates with the rest of ARM support by providing interfaces like `read_cpuid_part`, `platform_can_secondary_boot`, `platform_can_cpu_hotplug`, `platform_can_hotplug_cpu` and compile-time constants included by other source files. Its impact is usually architectural rather than standalone: the downstream behavior shows up where higher-level MM, trap, SMP, signal, VFP, or vDSO code expands it.

## Risks
Key risks here come from architecture-specific constants and inline behavior. Changes to `__ASMARM_SMP_PLAT_H`, `tlb_ops_need_broadcast`, `cache_ops_need_broadcast`, `cpu_logical_map` or `read_cpuid_part`, `platform_can_secondary_boot`, `platform_can_cpu_hotplug`, `platform_can_hotplug_cpu` can cause subtle ABI, MMU, trap, or CPU-mode regressions, and preprocessor gating via `#ifndef __ASMARM_SMP_PLAT_H`, `#ifndef CONFIG_SMP`, `#elif defined(CONFIG_SMP_ON_UP)`, `#ifndef CONFIG_MMU`, `#if !defined(CONFIG_SMP) || __LINUX_ARM_ARCH__ >= 7`, `#ifdef CONFIG_HOTPLUG_CPU` increases the chance that rare configurations behave differently from the common build.

## Test/Build Signals
Test and build coverage is mostly indirect: this file is validated when dependent ARM code compiles and when runtime paths using `__ASMARM_SMP_PLAT_H`, `tlb_ops_need_broadcast`, `cache_ops_need_broadcast`, `cpu_logical_map` behave correctly under the relevant configuration matrix. Sparse coverage is likely for rarely enabled conditional branches.
