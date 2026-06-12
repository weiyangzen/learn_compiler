# Research: sources/linux/arch/arm/include/asm/sync_bitops.h

## Purpose
This header defines ARM architecture support for `sync_bitops`. In this slice it acts as a contract file: it groups ARM-specific constants, inline helpers, declarations, or lightweight data-structure definitions that other ARM code includes to implement the subsystem.

## Important APIs/Data Structures
Important interfaces declared or encoded here include `_sync_test_and_set_bit`, `_sync_test_and_clear_bit`, `_sync_test_and_change_bit`, `__smp_mb__before_atomic`, `__smp_mb__after_atomic`. Compile-time constants/macros such as `__ASM_SYNC_BITOPS_H__`, `sync_set_bit`, `sync_clear_bit`, `sync_change_bit`, `sync_test_bit`, `sync_test_and_set_bit`, `sync_test_and_clear_bit`, `sync_test_and_change_bit`, `arch_sync_cmpxchg` and any additional labels or exports none in this file are the main data-bearing surface from this file.

## Control Flow
Control flow here is mostly inlined or delegated. Callers include this header and then branch through helpers such as `_sync_test_and_set_bit`, `_sync_test_and_clear_bit`, `_sync_test_and_change_bit`, `__smp_mb__before_atomic`, `__smp_mb__after_atomic`; compile-time conditionals `#ifndef __ASM_SYNC_BITOPS_H__` choose alternative definitions for CPU class, MMU state, SMP state, or ABI mode.

## Dependencies
Direct header dependencies are `<asm/bitops.h>`. Preprocessor conditions `#ifndef __ASM_SYNC_BITOPS_H__` show additional build-time dependencies on configuration or architecture mode.

## Integration Points
This file integrates with the rest of ARM support by providing interfaces like `_sync_test_and_set_bit`, `_sync_test_and_clear_bit`, `_sync_test_and_change_bit`, `__smp_mb__before_atomic`, `__smp_mb__after_atomic` and compile-time constants included by other source files. Its impact is usually architectural rather than standalone: the downstream behavior shows up where higher-level MM, trap, SMP, signal, VFP, or vDSO code expands it.

## Risks
Key risks here come from architecture-specific constants and inline behavior. Changes to `__ASM_SYNC_BITOPS_H__`, `sync_set_bit`, `sync_clear_bit`, `sync_change_bit`, `sync_test_bit`, `sync_test_and_set_bit`, `sync_test_and_clear_bit`, `sync_test_and_change_bit` or `_sync_test_and_set_bit`, `_sync_test_and_clear_bit`, `_sync_test_and_change_bit`, `__smp_mb__before_atomic`, `__smp_mb__after_atomic` can cause subtle ABI, MMU, trap, or CPU-mode regressions, and preprocessor gating via `#ifndef __ASM_SYNC_BITOPS_H__` increases the chance that rare configurations behave differently from the common build.

## Test/Build Signals
Test and build coverage is mostly indirect: this file is validated when dependent ARM code compiles and when runtime paths using `__ASM_SYNC_BITOPS_H__`, `sync_set_bit`, `sync_clear_bit`, `sync_change_bit`, `sync_test_bit`, `sync_test_and_set_bit`, `sync_test_and_clear_bit`, `sync_test_and_change_bit` behave correctly under the relevant configuration matrix. Sparse coverage is likely for rarely enabled conditional branches.
