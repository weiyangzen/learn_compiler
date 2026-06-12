# Research: sources/linux/arch/arm/include/asm/tls.h

## Purpose
This header defines ARM architecture support for `tls`. In this slice it acts as a contract file: it groups ARM-specific constants, inline helpers, declarations, or lightweight data-structure definitions that other ARM code includes to implement the subsystem.

## Important APIs/Data Structures
Important interfaces declared or encoded here include `barrier`, `set_tls`, `set_tpuser`. Compile-time constants/macros such as `__ASMARM_TLS_H`, `tls_emu`, `has_tls_reg`, `defer_tls_reg_update`, `switch_tls` and any additional labels or exports none in this file are the main data-bearing surface from this file.

## Control Flow
Control flow here is mostly inlined or delegated. Callers include this header and then branch through helpers such as `barrier`, `set_tls`, `set_tpuser`; compile-time conditionals `#ifndef __ASMARM_TLS_H`, `#ifdef __ASSEMBLY__`, `#ifdef CONFIG_SMP`, `#ifdef CONFIG_TLS_REG_EMUL`, `#elif defined(CONFIG_CPU_V6)`, `#elif defined(CONFIG_CPU_32v6K)`, `#ifndef __ASSEMBLY__`, `#ifdef CONFIG_KUSER_HELPERS` choose alternative definitions for CPU class, MMU state, SMP state, or ABI mode.

## Dependencies
Direct header dependencies are `<linux/compiler.h>`, `<asm/thread_info.h>`, `<asm/asm-offsets.h>`, `<asm/smp_plat.h>`. Preprocessor conditions `#ifndef __ASMARM_TLS_H`, `#ifdef __ASSEMBLY__`, `#ifdef CONFIG_SMP`, `#ifdef CONFIG_TLS_REG_EMUL`, `#elif defined(CONFIG_CPU_V6)`, `#elif defined(CONFIG_CPU_32v6K)`, `#ifndef __ASSEMBLY__`, `#ifdef CONFIG_KUSER_HELPERS` show additional build-time dependencies on configuration or architecture mode.

## Integration Points
This file integrates with the rest of ARM support by providing interfaces like `barrier`, `set_tls`, `set_tpuser` and compile-time constants included by other source files. Its impact is usually architectural rather than standalone: the downstream behavior shows up where higher-level MM, trap, SMP, signal, VFP, or vDSO code expands it.

## Risks
Key risks here come from architecture-specific constants and inline behavior. Changes to `__ASMARM_TLS_H`, `tls_emu`, `has_tls_reg`, `defer_tls_reg_update`, `switch_tls` or `barrier`, `set_tls`, `set_tpuser` can cause subtle ABI, MMU, trap, or CPU-mode regressions, and preprocessor gating via `#ifndef __ASMARM_TLS_H`, `#ifdef __ASSEMBLY__`, `#ifdef CONFIG_SMP`, `#ifdef CONFIG_TLS_REG_EMUL`, `#elif defined(CONFIG_CPU_V6)`, `#elif defined(CONFIG_CPU_32v6K)`, `#ifndef __ASSEMBLY__`, `#ifdef CONFIG_KUSER_HELPERS` increases the chance that rare configurations behave differently from the common build.

## Test/Build Signals
Test and build coverage is mostly indirect: this file is validated when dependent ARM code compiles and when runtime paths using `__ASMARM_TLS_H`, `tls_emu`, `has_tls_reg`, `defer_tls_reg_update`, `switch_tls` behave correctly under the relevant configuration matrix. Sparse coverage is likely for rarely enabled conditional branches.
