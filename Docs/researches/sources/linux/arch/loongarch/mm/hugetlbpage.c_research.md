# Research: sources/linux/arch/loongarch/mm/hugetlbpage.c

## Purpose
This file supplies LoongArch huge-page page-table helpers. It allocates or locates huge PTE storage and converts huge PMD-style entries into hardware TLB `entrylo` values.

## Important APIs/data structures
- `huge_pte_alloc(...)`: allocates page-table levels down to the PMD slot used as huge PTE storage.
- `huge_pte_offset(...)`: locates an existing huge-page entry.
- `pmd_to_entrylo(unsigned long pmd_val)`: transforms a huge PMD encoding into the format expected by TLB programming.
- Uses `pgd_t`, `p4d_t`, `pud_t`, `pmd_t`, `pte_t`.

## Control flow
- `huge_pte_alloc()` walks `pgd -> p4d -> pud -> pmd`, allocating intermediate levels as needed, then returns the PMD address cast as `pte_t *`.
- `huge_pte_offset()` walks existing page tables and returns `NULL` if any intermediate level is absent or the PMD slot is empty.
- `pmd_to_entrylo()` verifies the PMD carries `_PAGE_HUGE`, clears the huge marker, shifts the huge-global bit into the normal global-bit position, and returns the TLB payload.

## Dependencies
- Generic hugeTLB and page-table allocation helpers from `linux/hugetlb.h`, `asm/tlb.h`, `asm/tlbflush.h`.
- LoongArch page-format bits `_PAGE_HUGE`, `_PAGE_HGLOBAL`, `_PAGE_GLOBAL`.

## Integration points
- Consumed by huge page fault/install paths elsewhere in Linux MM.
- `pmd_to_entrylo()` is used by TLB update code in `mm/tlb.c` and assembly handlers in `mm/tlbex.S` to program large mappings.

## Risks
- This port stores huge mappings in PMD slots but exposes them as `pte_t *`; callers must respect that convention.
- `panic()` on a non-huge PMD in `pmd_to_entrylo()` makes format mismatches fatal.
- The huge-global bit rewrite is architecture-specific and easy to break during page-bit changes.

## Test/build signals
- Runtime signals: successful huge page allocation/fault handling and correct TLB programming for huge mappings.
- Failure signal: kernel panic from `pmd_to_entrylo()` if callers pass a non-huge entry.
