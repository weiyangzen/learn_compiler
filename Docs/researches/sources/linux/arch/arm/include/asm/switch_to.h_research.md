# Research: sources/linux/arch/arm/include/asm/switch_to.h

## Purpose
This header defines ARM architecture support for `switch_to`. In this slice it acts as a contract file: it groups ARM-specific constants, inline helpers, declarations, or lightweight data-structure definitions that other ARM code includes to implement the subsystem.

## Important APIs/Data Structures
Important interfaces declared or encoded here include `__complete_pending_tlbi`, `__this_cpu_write`. Compile-time constants/macros such as `__ASM_ARM_SWITCH_TO_H`, `__complete_pending_tlbi`, `switch_to` and any additional labels or exports none in this file are the main data-bearing surface from this file.

## Control Flow
Control flow here is mostly inlined or delegated. Callers include this header and then branch through helpers such as `__complete_pending_tlbi`, `__this_cpu_write`; compile-time conditionals `#ifndef __ASM_ARM_SWITCH_TO_H`, `#if defined(CONFIG_PREEMPTION) && defined(CONFIG_SMP) && defined(CONFIG_CPU_V7)` choose alternative definitions for CPU class, MMU state, SMP state, or ABI mode.

## Dependencies
Direct header dependencies are `<linux/thread_info.h>`, `<asm/smp_plat.h>`. Preprocessor conditions `#ifndef __ASM_ARM_SWITCH_TO_H`, `#if defined(CONFIG_PREEMPTION) && defined(CONFIG_SMP) && defined(CONFIG_CPU_V7)` show additional build-time dependencies on configuration or architecture mode.

## Integration Points
This file integrates with the rest of ARM support by providing interfaces like `__complete_pending_tlbi`, `__this_cpu_write` and compile-time constants included by other source files. Its impact is usually architectural rather than standalone: the downstream behavior shows up where higher-level MM, trap, SMP, signal, VFP, or vDSO code expands it.

## Risks
Key risks here come from architecture-specific constants and inline behavior. Changes to `__ASM_ARM_SWITCH_TO_H`, `__complete_pending_tlbi`, `switch_to` or `__complete_pending_tlbi`, `__this_cpu_write` can cause subtle ABI, MMU, trap, or CPU-mode regressions, and preprocessor gating via `#ifndef __ASM_ARM_SWITCH_TO_H`, `#if defined(CONFIG_PREEMPTION) && defined(CONFIG_SMP) && defined(CONFIG_CPU_V7)` increases the chance that rare configurations behave differently from the common build.

## Test/Build Signals
Test and build coverage is mostly indirect: this file is validated when dependent ARM code compiles and when runtime paths using `__ASM_ARM_SWITCH_TO_H`, `__complete_pending_tlbi`, `switch_to` behave correctly under the relevant configuration matrix. Sparse coverage is likely for rarely enabled conditional branches.
