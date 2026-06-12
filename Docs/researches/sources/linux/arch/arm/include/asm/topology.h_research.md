# Research: sources/linux/arch/arm/include/asm/topology.h

## Purpose
This header defines ARM architecture support for `topology`. In this slice it acts as a contract file: it groups ARM-specific constants, inline helpers, declarations, or lightweight data-structure definitions that other ARM code includes to implement the subsystem.

## Important APIs/Data Structures
Important interfaces declared or encoded here include `init_cpu_topology`, `store_cpu_topology`. Compile-time constants/macros such as `_ASM_ARM_TOPOLOGY_H`, `arch_set_freq_scale`, `arch_scale_freq_capacity`, `arch_scale_freq_invariant`, `arch_scale_freq_ref`, `arch_scale_cpu_capacity`, `arch_update_cpu_topology`, `arch_scale_hw_pressure`, `arch_update_hw_pressure` and any additional labels or exports none in this file are the main data-bearing surface from this file.

## Control Flow
Control flow here is mostly inlined or delegated. Callers include this header and then branch through helpers such as `init_cpu_topology`, `store_cpu_topology`; compile-time conditionals `#ifndef _ASM_ARM_TOPOLOGY_H`, `#ifdef CONFIG_ARM_CPU_TOPOLOGY`, `#ifndef CONFIG_BL_SWITCHER` choose alternative definitions for CPU class, MMU state, SMP state, or ABI mode.

## Dependencies
Direct header dependencies are `<linux/cpumask.h>`, `<linux/arch_topology.h>`, `<asm-generic/topology.h>`. Preprocessor conditions `#ifndef _ASM_ARM_TOPOLOGY_H`, `#ifdef CONFIG_ARM_CPU_TOPOLOGY`, `#ifndef CONFIG_BL_SWITCHER` show additional build-time dependencies on configuration or architecture mode.

## Integration Points
This file integrates with the rest of ARM support by providing interfaces like `init_cpu_topology`, `store_cpu_topology` and compile-time constants included by other source files. Its impact is usually architectural rather than standalone: the downstream behavior shows up where higher-level MM, trap, SMP, signal, VFP, or vDSO code expands it.

## Risks
Key risks here come from architecture-specific constants and inline behavior. Changes to `_ASM_ARM_TOPOLOGY_H`, `arch_set_freq_scale`, `arch_scale_freq_capacity`, `arch_scale_freq_invariant`, `arch_scale_freq_ref`, `arch_scale_cpu_capacity`, `arch_update_cpu_topology`, `arch_scale_hw_pressure` or `init_cpu_topology`, `store_cpu_topology` can cause subtle ABI, MMU, trap, or CPU-mode regressions, and preprocessor gating via `#ifndef _ASM_ARM_TOPOLOGY_H`, `#ifdef CONFIG_ARM_CPU_TOPOLOGY`, `#ifndef CONFIG_BL_SWITCHER` increases the chance that rare configurations behave differently from the common build.

## Test/Build Signals
Test and build coverage is mostly indirect: this file is validated when dependent ARM code compiles and when runtime paths using `_ASM_ARM_TOPOLOGY_H`, `arch_set_freq_scale`, `arch_scale_freq_capacity`, `arch_scale_freq_invariant`, `arch_scale_freq_ref`, `arch_scale_cpu_capacity`, `arch_update_cpu_topology`, `arch_scale_hw_pressure` behave correctly under the relevant configuration matrix. Sparse coverage is likely for rarely enabled conditional branches.
