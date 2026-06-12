# Research: sources/linux/arch/arm/include/asm/vmlinux.lds.h

## Purpose
This header defines ARM architecture support for `vmlinux.lds`. In this slice it acts as a contract file: it groups ARM-specific constants, inline helpers, declarations, or lightweight data-structure definitions that other ARM code includes to implement the subsystem.

## Important APIs/Data Structures
Important interfaces declared or encoded here include `ALIGN_FUNCTION`, `ARM_LMA`, `SIZEOF`, `PROVIDE`. Compile-time constants/macros such as `ARM_CPU_DISCARD`, `ARM_CPU_KEEP`, `ARM_EXIT_KEEP`, `ARM_EXIT_DISCARD`, `ARM_MMU_KEEP`, `ARM_MMU_DISCARD`, `NOCROSSREFS`, `OVERLAY_KEEP`, `ARM_LMA`, `PROC_INFO` and any additional labels or exports none in this file are the main data-bearing surface from this file.

## Control Flow
Control flow here is mostly inlined or delegated. Callers include this header and then branch through helpers such as `ALIGN_FUNCTION`, `ARM_LMA`, `SIZEOF`, `PROVIDE`; compile-time conditionals `#ifdef CONFIG_HOTPLUG_CPU`, `#if (defined(CONFIG_SMP_ON_UP) && !defined(CONFIG_DEBUG_SPINLOCK)) || \`, `#ifdef CONFIG_MMU`, `#ifdef CONFIG_LD_IS_LLD`, `#ifdef CONFIG_LD_CAN_USE_KEEP_IN_OVERLAY` choose alternative definitions for CPU class, MMU state, SMP state, or ABI mode.

## Dependencies
Direct header dependencies are `<asm-generic/vmlinux.lds.h>`. Preprocessor conditions `#ifdef CONFIG_HOTPLUG_CPU`, `#if (defined(CONFIG_SMP_ON_UP) && !defined(CONFIG_DEBUG_SPINLOCK)) || \`, `#ifdef CONFIG_MMU`, `#ifdef CONFIG_LD_IS_LLD`, `#ifdef CONFIG_LD_CAN_USE_KEEP_IN_OVERLAY` show additional build-time dependencies on configuration or architecture mode.

## Integration Points
This file integrates with the rest of ARM support by providing interfaces like `ALIGN_FUNCTION`, `ARM_LMA`, `SIZEOF`, `PROVIDE` and compile-time constants included by other source files. Its impact is usually architectural rather than standalone: the downstream behavior shows up where higher-level MM, trap, SMP, signal, VFP, or vDSO code expands it.

## Risks
Key risks here come from architecture-specific constants and inline behavior. Changes to `ARM_CPU_DISCARD`, `ARM_CPU_KEEP`, `ARM_EXIT_KEEP`, `ARM_EXIT_DISCARD`, `ARM_MMU_KEEP`, `ARM_MMU_DISCARD`, `NOCROSSREFS`, `OVERLAY_KEEP` or `ALIGN_FUNCTION`, `ARM_LMA`, `SIZEOF`, `PROVIDE` can cause subtle ABI, MMU, trap, or CPU-mode regressions, and preprocessor gating via `#ifdef CONFIG_HOTPLUG_CPU`, `#if (defined(CONFIG_SMP_ON_UP) && !defined(CONFIG_DEBUG_SPINLOCK)) || \`, `#ifdef CONFIG_MMU`, `#ifdef CONFIG_LD_IS_LLD`, `#ifdef CONFIG_LD_CAN_USE_KEEP_IN_OVERLAY` increases the chance that rare configurations behave differently from the common build.

## Test/Build Signals
Test and build coverage is mostly indirect: this file is validated when dependent ARM code compiles and when runtime paths using `ARM_CPU_DISCARD`, `ARM_CPU_KEEP`, `ARM_EXIT_KEEP`, `ARM_EXIT_DISCARD`, `ARM_MMU_KEEP`, `ARM_MMU_DISCARD`, `NOCROSSREFS`, `OVERLAY_KEEP` behave correctly under the relevant configuration matrix. Sparse coverage is likely for rarely enabled conditional branches.
