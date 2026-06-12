# Research: sources/linux/arch/arm/include/asm/virt.h

## Purpose
This header defines ARM architecture support for `virt`. In this slice it acts as a contract file: it groups ARM-specific constants, inline helpers, declarations, or lightweight data-structure definitions that other ARM code includes to implement the subsystem.

## Important APIs/Data Structures
Important interfaces declared or encoded here include `sync_cache_r`, `hyp_mode_check`. Compile-time constants/macros such as `VIRT_H`, `BOOT_CPU_MODE_MISMATCH`, `__boot_cpu_mode`, `sync_boot_mode`, `HVC_SET_VECTORS`, `HVC_SOFT_RESTART`, `HVC_STUB_ERR` and any additional labels or exports none in this file are the main data-bearing surface from this file.

## Control Flow
Control flow here is mostly inlined or delegated. Callers include this header and then branch through helpers such as `sync_cache_r`, `hyp_mode_check`; compile-time conditionals `#ifndef VIRT_H`, `#ifndef __ASSEMBLY__`, `#ifdef CONFIG_ARM_VIRT_EXT`, `#ifndef ZIMAGE` choose alternative definitions for CPU class, MMU state, SMP state, or ABI mode.

## Dependencies
Direct header dependencies are `<asm/ptrace.h>`, `<asm/cacheflush.h>`. Preprocessor conditions `#ifndef VIRT_H`, `#ifndef __ASSEMBLY__`, `#ifdef CONFIG_ARM_VIRT_EXT`, `#ifndef ZIMAGE` show additional build-time dependencies on configuration or architecture mode.

## Integration Points
This file integrates with the rest of ARM support by providing interfaces like `sync_cache_r`, `hyp_mode_check` and compile-time constants included by other source files. Its impact is usually architectural rather than standalone: the downstream behavior shows up where higher-level MM, trap, SMP, signal, VFP, or vDSO code expands it.

## Risks
Key risks here come from architecture-specific constants and inline behavior. Changes to `VIRT_H`, `BOOT_CPU_MODE_MISMATCH`, `__boot_cpu_mode`, `sync_boot_mode`, `HVC_SET_VECTORS`, `HVC_SOFT_RESTART`, `HVC_STUB_ERR` or `sync_cache_r`, `hyp_mode_check` can cause subtle ABI, MMU, trap, or CPU-mode regressions, and preprocessor gating via `#ifndef VIRT_H`, `#ifndef __ASSEMBLY__`, `#ifdef CONFIG_ARM_VIRT_EXT`, `#ifndef ZIMAGE` increases the chance that rare configurations behave differently from the common build.

## Test/Build Signals
Test and build coverage is mostly indirect: this file is validated when dependent ARM code compiles and when runtime paths using `VIRT_H`, `BOOT_CPU_MODE_MISMATCH`, `__boot_cpu_mode`, `sync_boot_mode`, `HVC_SET_VECTORS`, `HVC_SOFT_RESTART`, `HVC_STUB_ERR` behave correctly under the relevant configuration matrix. Sparse coverage is likely for rarely enabled conditional branches.
