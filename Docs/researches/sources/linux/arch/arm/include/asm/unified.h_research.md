# Research: sources/linux/arch/arm/include/asm/unified.h

## Purpose
This header defines ARM architecture support for `unified`. In this slice it acts as a contract file: it groups ARM-specific constants, inline helpers, declarations, or lightweight data-structure definitions that other ARM code includes to implement the subsystem.

## Important APIs/Data Structures
Important interfaces declared or encoded here include `__ASM_UNIFIED_H`, `AR_CLASS`, `M_CLASS`, `PSR_ISETSTATE`, `ARM`, `THUMB`, `W`, `WASM`. Compile-time constants/macros such as `__ASM_UNIFIED_H`, `AR_CLASS`, `M_CLASS`, `PSR_ISETSTATE`, `ARM`, `THUMB`, `W`, `WASM` and any additional labels or exports none in this file are the main data-bearing surface from this file.

## Control Flow
This file is mainly declarative. The only local control structure is preprocessor branching through `#ifndef __ASM_UNIFIED_H`, `#if defined(__ASSEMBLY__)`, `#ifdef CONFIG_CPU_V7M`, `#ifdef CONFIG_THUMB2_KERNEL`, `#ifdef __ASSEMBLY__`, and downstream runtime flow is determined by whatever code expands these constants or macros.

## Dependencies
This file has no explicit `#include` list in the local source, so its dependencies are mainly the assembler/C context that includes it plus preprocessor gates `#ifndef __ASM_UNIFIED_H`, `#if defined(__ASSEMBLY__)`, `#ifdef CONFIG_CPU_V7M`, `#ifdef CONFIG_THUMB2_KERNEL`, `#ifdef __ASSEMBLY__`.

## Integration Points
This file integrates with the rest of ARM support by providing interfaces like none in this file and compile-time constants included by other source files. Its impact is usually architectural rather than standalone: the downstream behavior shows up where higher-level MM, trap, SMP, signal, VFP, or vDSO code expands it.

## Risks
Key risks here come from architecture-specific constants and inline behavior. Changes to `__ASM_UNIFIED_H`, `AR_CLASS`, `M_CLASS`, `PSR_ISETSTATE`, `ARM`, `THUMB`, `W`, `WASM` or none in this file can cause subtle ABI, MMU, trap, or CPU-mode regressions, and preprocessor gating via `#ifndef __ASM_UNIFIED_H`, `#if defined(__ASSEMBLY__)`, `#ifdef CONFIG_CPU_V7M`, `#ifdef CONFIG_THUMB2_KERNEL`, `#ifdef __ASSEMBLY__` increases the chance that rare configurations behave differently from the common build.

## Test/Build Signals
Test and build coverage is mostly indirect: this file is validated when dependent ARM code compiles and when runtime paths using `__ASM_UNIFIED_H`, `AR_CLASS`, `M_CLASS`, `PSR_ISETSTATE`, `ARM`, `THUMB`, `W`, `WASM` behave correctly under the relevant configuration matrix. Sparse coverage is likely for rarely enabled conditional branches.
