# Research: sources/linux/include/asm-generic/pgtable-nopmd.h

## Purpose
Folds the PMD page-table level into PUD for architectures without a PMD level.

## Important APIs/Data Structures
- Inline functions: `PMD_SIZE`, `pud_bad`, `pud_present`, `pud_user`, `pud_leaf`, `pud_clear`, `set_pud`, `pmd_offset`, `pmd_val`, `pud_page`, `pud_pgtable`, `pmd_alloc_one`.
- Macros and aliases: `__PAGETABLE_PMD_FOLDED`, `PMD_SHIFT`, `PTRS_PER_PMD`, `PMD_SIZE`, `PMD_MASK`, `pmd_ERROR(pmd)`, `pud_populate(mm, pmd, pte)`, `set_pud(pudptr, pudval)`, `pmd_offset`, `pmd_val(x)`, `__pmd(x)`, `pud_page(pud)`, `pud_pgtable(pud)`, `pmd_alloc_one(mm, address)`, `pmd_free_tlb(tlb, x, a)`, `pmd_addr_end(addr, end)`.
- Data declarations: struct `mm_struct`, 1 typedef declaration(s).

## Control Flow
Callers enter through the inline helpers (`PMD_SIZE()`, `pud_bad()`, `pud_present()`, `pud_user()`, `pud_leaf()`, `pud_clear()`, `set_pud()`, `pmd_offset()`...); those helpers usually reduce to arithmetic on arguments, architecture hook calls, or fallback macros at compile time. Architecture-provided symbols can short-circuit defaults through guards such as `_PGTABLE_NOPMD_H`.

## Dependencies
- Includes: `<asm-generic/pgtable-nopud.h>`.
- Configuration symbols: None visible in this header.

## Integration Points
It integrates with the memory-management core and architecture page-table code, so compile-time configuration selects much of the behavior. Integration is mainly through macro aliases consumed by generic kernel headers, inline APIs compiled into call sites. Consumers depend on the exact symbol names and on whether architecture headers define overrides before this file is included.

## Risks
- MM and page-table fallbacks are highly configuration-sensitive; an apparently no-op helper may be correct only for cache-coherent or folded-page-table architectures.
- ABI and user-access helpers must preserve type width, sign extension, and fault-return behavior for both native and compat tasks.
- Many symbols are macro-selected, so include order and architecture override timing can silently change semantics without producing local compile errors.

## Test/Build Signals
- Primary validation is compile coverage under architectures that include this asm-generic header, with both default fallback and architecture-override configurations where applicable.
- MM selftests, hugepage/userfaultfd tests, and boot-time page-table initialization exercise the relevant paths.
