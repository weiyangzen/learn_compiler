# Research: sources/linux/include/asm-generic/pgtable-nopud.h

## Purpose
Folds the PUD page-table level into P4D for architectures without a PUD level.

## Important APIs/Data Structures
- Inline functions: `PUD_SIZE`, `p4d_bad`, `p4d_present`, `p4d_clear`, `set_p4d`, `pud_val`, `p4d_page`, `p4d_pgtable`.
- Macros and aliases: `__PAGETABLE_PUD_FOLDED`, `PUD_SHIFT`, `PTRS_PER_PUD`, `PUD_SIZE`, `PUD_MASK`, `pud_ERROR(pud)`, `p4d_populate(mm, p4d, pud)`, `p4d_populate_safe(mm, p4d, pud)`, `set_p4d(p4dptr, p4dval)`, `pud_offset`, `pud_val(x)`, `__pud(x)`, `p4d_page(p4d)`, `p4d_pgtable(p4d)`, `pud_alloc_one(mm, address)`, `pud_free(mm, x)`, `pud_free_tlb(tlb, x, a)`, `pud_addr_end(addr, end)`.
- Data declarations: 1 typedef declaration(s).

## Control Flow
Callers enter through the inline helpers (`PUD_SIZE()`, `p4d_bad()`, `p4d_present()`, `p4d_clear()`, `set_p4d()`, `pud_val()`, `p4d_page()`, `p4d_pgtable()`); those helpers usually reduce to arithmetic on arguments, architecture hook calls, or fallback macros at compile time. Architecture-provided symbols can short-circuit defaults through guards such as `_PGTABLE_NOPUD_H`.

## Dependencies
- Includes: `<asm-generic/pgtable-nop4d.h>`.
- Configuration symbols: None visible in this header.

## Integration Points
It integrates with the memory-management core and architecture page-table code, so compile-time configuration selects much of the behavior. Integration is mainly through macro aliases consumed by generic kernel headers, inline APIs compiled into call sites. Consumers depend on the exact symbol names and on whether architecture headers define overrides before this file is included.

## Risks
- MM and page-table fallbacks are highly configuration-sensitive; an apparently no-op helper may be correct only for cache-coherent or folded-page-table architectures.
- Many symbols are macro-selected, so include order and architecture override timing can silently change semantics without producing local compile errors.

## Test/Build Signals
- Primary validation is compile coverage under architectures that include this asm-generic header, with both default fallback and architecture-override configurations where applicable.
- MM selftests, hugepage/userfaultfd tests, and boot-time page-table initialization exercise the relevant paths.
