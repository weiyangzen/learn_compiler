# Research: sources/linux/arch/arm/include/asm/v7m.h

## Purpose
This header defines ARM architecture support for `v7m`. In this slice it acts as a contract file: it groups ARM-specific constants, inline helpers, declarations, or lightweight data-structure definitions that other ARM code includes to implement the subsystem.

## Important APIs/Data Structures
Important interfaces declared or encoded here include `armv7m_restart`. Compile-time constants/macros such as `V7M_SCS_ICTR`, `V7M_SCS_ICTR_INTLINESNUM_MASK`, `BASEADDR_V7M_SCB`, `V7M_SCB_CPUID`, `V7M_SCB_ICSR`, `V7M_SCB_ICSR_PENDSVSET`, `V7M_SCB_ICSR_PENDSVCLR`, `V7M_SCB_ICSR_RETTOBASE`, `V7M_SCB_ICSR_VECTACTIVE`, `V7M_SCB_VTOR` and any additional labels or exports none in this file are the main data-bearing surface from this file.

## Control Flow
Control flow here is mostly inlined or delegated. Callers include this header and then branch through helpers such as `armv7m_restart`; compile-time conditionals `#ifndef __ASSEMBLY__` choose alternative definitions for CPU class, MMU state, SMP state, or ABI mode.

## Dependencies
This file has no explicit `#include` list in the local source, so its dependencies are mainly the assembler/C context that includes it plus preprocessor gates `#ifndef __ASSEMBLY__`.

## Integration Points
This file integrates with the rest of ARM support by providing interfaces like `armv7m_restart` and compile-time constants included by other source files. Its impact is usually architectural rather than standalone: the downstream behavior shows up where higher-level MM, trap, SMP, signal, VFP, or vDSO code expands it.

## Risks
Key risks here come from architecture-specific constants and inline behavior. Changes to `V7M_SCS_ICTR`, `V7M_SCS_ICTR_INTLINESNUM_MASK`, `BASEADDR_V7M_SCB`, `V7M_SCB_CPUID`, `V7M_SCB_ICSR`, `V7M_SCB_ICSR_PENDSVSET`, `V7M_SCB_ICSR_PENDSVCLR`, `V7M_SCB_ICSR_RETTOBASE` or `armv7m_restart` can cause subtle ABI, MMU, trap, or CPU-mode regressions, and preprocessor gating via `#ifndef __ASSEMBLY__` increases the chance that rare configurations behave differently from the common build.

## Test/Build Signals
Test and build coverage is mostly indirect: this file is validated when dependent ARM code compiles and when runtime paths using `V7M_SCS_ICTR`, `V7M_SCS_ICTR_INTLINESNUM_MASK`, `BASEADDR_V7M_SCB`, `V7M_SCB_CPUID`, `V7M_SCB_ICSR`, `V7M_SCB_ICSR_PENDSVSET`, `V7M_SCB_ICSR_PENDSVCLR`, `V7M_SCB_ICSR_RETTOBASE` behave correctly under the relevant configuration matrix. Sparse coverage is likely for rarely enabled conditional branches.
