# Research: sources/linux/arch/arm/include/asm/smp.h

## Purpose
This header defines ARM architecture support for `smp`. In this slice it acts as a contract file: it groups ARM-specific constants, inline helpers, declarations, or lightweight data-structure definitions that other ARM code includes to implement the subsystem.

## Important APIs/Data Structures
Important interfaces declared or encoded here include `show_ipi_list`, `handle_IPI`, `smp_init_cpus`, `set_smp_ipi_range`, `secondary_start_kernel`, `secondary_startup`, `secondary_startup_arm`, `__cpu_disable`, `__cpu_die`, `arch_send_call_function_single_ipi`. Compile-time constants/macros such as `__ASM_ARM_SMP_H`, `raw_smp_processor_id`, `CPU_METHOD_OF_DECLARE` and any additional labels or exports none in this file are the main data-bearing surface from this file.

## Control Flow
Control flow here is mostly inlined or delegated. Callers include this header and then branch through helpers such as `show_ipi_list`, `handle_IPI`, `smp_init_cpus`, `set_smp_ipi_range`, `secondary_start_kernel`, `secondary_startup`, `secondary_startup_arm`, `__cpu_disable`; compile-time conditionals `#ifndef __ASM_ARM_SMP_H`, `#ifndef CONFIG_SMP`, `#ifdef CONFIG_SMP`, `#ifdef CONFIG_HOTPLUG_CPU` choose alternative definitions for CPU class, MMU state, SMP state, or ABI mode.

## Dependencies
Direct header dependencies are `<linux/threads.h>`, `<linux/cpumask.h>`, `<linux/thread_info.h>`. Preprocessor conditions `#ifndef __ASM_ARM_SMP_H`, `#ifndef CONFIG_SMP`, `#ifdef CONFIG_SMP`, `#ifdef CONFIG_HOTPLUG_CPU` show additional build-time dependencies on configuration or architecture mode.

## Integration Points
This file integrates with the rest of ARM support by providing interfaces like `show_ipi_list`, `handle_IPI`, `smp_init_cpus`, `set_smp_ipi_range`, `secondary_start_kernel`, `secondary_startup`, `secondary_startup_arm`, `__cpu_disable` and compile-time constants included by other source files. Its impact is usually architectural rather than standalone: the downstream behavior shows up where higher-level MM, trap, SMP, signal, VFP, or vDSO code expands it.

## Risks
Key risks here come from architecture-specific constants and inline behavior. Changes to `__ASM_ARM_SMP_H`, `raw_smp_processor_id`, `CPU_METHOD_OF_DECLARE` or `show_ipi_list`, `handle_IPI`, `smp_init_cpus`, `set_smp_ipi_range`, `secondary_start_kernel`, `secondary_startup`, `secondary_startup_arm`, `__cpu_disable` can cause subtle ABI, MMU, trap, or CPU-mode regressions, and preprocessor gating via `#ifndef __ASM_ARM_SMP_H`, `#ifndef CONFIG_SMP`, `#ifdef CONFIG_SMP`, `#ifdef CONFIG_HOTPLUG_CPU` increases the chance that rare configurations behave differently from the common build.

## Test/Build Signals
Test and build coverage is mostly indirect: this file is validated when dependent ARM code compiles and when runtime paths using `__ASM_ARM_SMP_H`, `raw_smp_processor_id`, `CPU_METHOD_OF_DECLARE` behave correctly under the relevant configuration matrix. Sparse coverage is likely for rarely enabled conditional branches.
