# Research: sources/linux/arch/arm/include/asm/pgtable-2level.h

## Purpose
This header contributes to ARM page-table layout or page-table helper policy. It encodes table geometry, descriptor bits, or helper entry points that higher-level MM code uses to build mappings and manage TLB-visible state.

## Important APIs/Data Structures
Important interfaces declared or encoded here include `flush_pmd_entry`, `clean_pmd_entry`. Compile-time constants/macros such as `_ASM_PGTABLE_2LEVEL_H`, `__PAGETABLE_PMD_FOLDED`, `PTRS_PER_PTE`, `PTRS_PER_PMD`, `PTRS_PER_PGD`, `PTE_HWTABLE_PTRS`, `PTE_HWTABLE_OFF`, `PTE_HWTABLE_SIZE`, `MAX_POSSIBLE_PHYSMEM_BITS`, `PMD_SHIFT` and any additional labels or exports none in this file are the main data-bearing surface from this file.

## Control Flow
Control flow here is mostly inlined or delegated. Callers include this header and then branch through helpers such as `flush_pmd_entry`, `clean_pmd_entry`; compile-time conditionals `#ifndef _ASM_PGTABLE_2LEVEL_H`, `#ifndef __ASSEMBLY__` choose alternative definitions for CPU class, MMU state, SMP state, or ABI mode.

## Dependencies
This file has no explicit `#include` list in the local source, so its dependencies are mainly the assembler/C context that includes it plus preprocessor gates `#ifndef _ASM_PGTABLE_2LEVEL_H`, `#ifndef __ASSEMBLY__`.

## Integration Points
This file integrates with the rest of ARM support by providing interfaces like `flush_pmd_entry`, `clean_pmd_entry` and compile-time constants included by other source files. Its impact is usually architectural rather than standalone: the downstream behavior shows up where higher-level MM, trap, SMP, signal, VFP, or vDSO code expands it.

## Risks
Key risks here come from architecture-specific constants and inline behavior. Changes to `_ASM_PGTABLE_2LEVEL_H`, `__PAGETABLE_PMD_FOLDED`, `PTRS_PER_PTE`, `PTRS_PER_PMD`, `PTRS_PER_PGD`, `PTE_HWTABLE_PTRS`, `PTE_HWTABLE_OFF`, `PTE_HWTABLE_SIZE` or `flush_pmd_entry`, `clean_pmd_entry` can cause subtle ABI, MMU, trap, or CPU-mode regressions, and preprocessor gating via `#ifndef _ASM_PGTABLE_2LEVEL_H`, `#ifndef __ASSEMBLY__` increases the chance that rare configurations behave differently from the common build.

## Test/Build Signals
Test and build coverage is mostly indirect: this file is validated when dependent ARM code compiles and when runtime paths using `_ASM_PGTABLE_2LEVEL_H`, `__PAGETABLE_PMD_FOLDED`, `PTRS_PER_PTE`, `PTRS_PER_PMD`, `PTRS_PER_PGD`, `PTE_HWTABLE_PTRS`, `PTE_HWTABLE_OFF`, `PTE_HWTABLE_SIZE` behave correctly under the relevant configuration matrix. Sparse coverage is likely for rarely enabled conditional branches.
