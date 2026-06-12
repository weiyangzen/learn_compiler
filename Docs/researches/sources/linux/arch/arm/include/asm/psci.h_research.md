# Research: sources/linux/arch/arm/include/asm/psci.h

## Purpose
This header defines ARM architecture support for `psci`. In this slice it acts as a contract file: it groups ARM-specific constants, inline helpers, declarations, or lightweight data-structure definitions that other ARM code includes to implement the subsystem.

## Important APIs/Data Structures
Important interfaces declared or encoded here include `psci_smp_available`. Compile-time constants/macros such as `__ASM_ARM_PSCI_H` and any additional labels or exports none in this file are the main data-bearing surface from this file.

## Control Flow
Control flow here is mostly inlined or delegated. Callers include this header and then branch through helpers such as `psci_smp_available`; compile-time conditionals `#ifndef __ASM_ARM_PSCI_H`, `#if defined(CONFIG_SMP) && defined(CONFIG_ARM_PSCI)` choose alternative definitions for CPU class, MMU state, SMP state, or ABI mode.

## Dependencies
This file has no explicit `#include` list in the local source, so its dependencies are mainly the assembler/C context that includes it plus preprocessor gates `#ifndef __ASM_ARM_PSCI_H`, `#if defined(CONFIG_SMP) && defined(CONFIG_ARM_PSCI)`.

## Integration Points
This file integrates with the rest of ARM support by providing interfaces like `psci_smp_available` and compile-time constants included by other source files. Its impact is usually architectural rather than standalone: the downstream behavior shows up where higher-level MM, trap, SMP, signal, VFP, or vDSO code expands it.

## Risks
Key risks here come from architecture-specific constants and inline behavior. Changes to `__ASM_ARM_PSCI_H` or `psci_smp_available` can cause subtle ABI, MMU, trap, or CPU-mode regressions, and preprocessor gating via `#ifndef __ASM_ARM_PSCI_H`, `#if defined(CONFIG_SMP) && defined(CONFIG_ARM_PSCI)` increases the chance that rare configurations behave differently from the common build.

## Test/Build Signals
Test and build coverage is mostly indirect: this file is validated when dependent ARM code compiles and when runtime paths using `__ASM_ARM_PSCI_H` behave correctly under the relevant configuration matrix. Sparse coverage is likely for rarely enabled conditional branches.
