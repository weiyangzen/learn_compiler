# Research: sources/linux/include/asm-generic/pgalloc.h

## Purpose
Provides generic page-table allocation/freeing helpers for PTE/PMD/PUD/P4D levels and page-table ctor/dtor integration.

## Important APIs/Data Structures
- Inline functions: `GFP_PGTABLE_KERNEL`, `__pte_alloc_one_kernel`, `pte_alloc_one_kernel`, `pagetable_pte_ctor`, `__pte_alloc_one`, `pte_alloc_one`, `pagetable_pmd_ctor`, `pmd_alloc_one`, `__pud_alloc_one`, `pud_alloc_one`, `pud_free`, `__p4d_alloc_one`, `p4d_alloc_one`, `p4d_free`, `__pgd_alloc`, `pgd_free`.
- Macros and aliases: `GFP_PGTABLE_KERNEL`, `GFP_PGTABLE_USER`, `__pte_alloc_one_kernel(...)`, `pte_alloc_one_kernel(...)`, `__pte_alloc_one(...)`, `pte_alloc_one(...)`, `pmd_alloc_one(...)`, `__pud_alloc_one(...)`, `pud_alloc_one(...)`, `__p4d_alloc_one(...)`, `p4d_alloc_one(...)`, `__pgd_alloc(...)`.
- Data declarations: struct `ptdesc`, struct `ptdesc`, struct `ptdesc`, struct `ptdesc`, struct `ptdesc`, struct `ptdesc`, struct `ptdesc`, struct `ptdesc`.

## Control Flow
Callers enter through the inline helpers (`GFP_PGTABLE_KERNEL()`, `__pte_alloc_one_kernel()`, `pte_alloc_one_kernel()`, `pagetable_pte_ctor()`, `__pte_alloc_one()`, `pte_alloc_one()`, `pagetable_pmd_ctor()`, `pmd_alloc_one()`...); those helpers usually reduce to arithmetic on arguments, architecture hook calls, or fallback macros at compile time. Configuration branches visible here include `CONFIG_MMU`, `CONFIG_PGTABLE_LEVELS`.

## Dependencies
- Includes: None visible in this header.
- Configuration symbols: `CONFIG_MMU`, `CONFIG_PGTABLE_LEVELS`.

## Integration Points
It integrates with the memory-management core and architecture page-table code, so compile-time configuration selects much of the behavior. Integration is mainly through macro aliases consumed by generic kernel headers, inline APIs compiled into call sites. Consumers depend on the exact symbol names and on whether architecture headers define overrides before this file is included.

## Risks
- MM and page-table fallbacks are highly configuration-sensitive; an apparently no-op helper may be correct only for cache-coherent or folded-page-table architectures.
- ABI and user-access helpers must preserve type width, sign extension, and fault-return behavior for both native and compat tasks.
- Many symbols are macro-selected, so include order and architecture override timing can silently change semantics without producing local compile errors.

## Test/Build Signals
- Primary validation is compile coverage under architectures that include this asm-generic header, with both default fallback and architecture-override configurations where applicable.
- Build matrices should toggle visible configuration branches such as `CONFIG_MMU`, `CONFIG_PGTABLE_LEVELS`.
