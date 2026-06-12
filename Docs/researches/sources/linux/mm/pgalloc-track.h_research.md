# Research: sources/linux/mm/pgalloc-track.h

## Purpose

`pgalloc-track.h` provides small allocation wrappers for page-table walks that need to know which page-table levels were newly allocated. It mirrors normal `p4d_alloc`, `pud_alloc`, `pmd_alloc`, and kernel PTE allocation behavior while setting bits in a caller-provided `pgtbl_mod_mask`.

## Important APIs and Data Structures

- `p4d_alloc_track(struct mm_struct *mm, pgd_t *pgd, unsigned long address, pgtbl_mod_mask *mod_mask)`
- `pud_alloc_track(struct mm_struct *mm, p4d_t *p4d, unsigned long address, pgtbl_mod_mask *mod_mask)`
- `pmd_alloc_track(struct mm_struct *mm, pud_t *pud, unsigned long address, pgtbl_mod_mask *mod_mask)`
- `pte_alloc_kernel_track(pmd, address, mask)` macro
- Modification flags: `PGTBL_PGD_MODIFIED`, `PGTBL_P4D_MODIFIED`, and `PGTBL_PMD_MODIFIED`.

## Control Flow

Each helper checks whether the current upper-level entry is empty. If it is empty, the helper calls the corresponding allocator (`__p4d_alloc()`, `__pud_alloc()`, `__pmd_alloc()`, or `__pte_alloc_kernel()`). On allocation failure it returns `NULL`. On success it ORs the appropriate modification bit into `mod_mask` and returns the offset pointer for the requested address.

The `pte_alloc_kernel_track()` macro folds the allocation, modification marking, and `pte_offset_kernel()` result into one expression. If allocation fails, the result is `NULL`; otherwise the PMD-modified bit is set when a PTE table had to be allocated.

## Dependencies

The tracked upper-level helpers compile only under `CONFIG_MMU`. They depend on core page-table types and allocation functions declared elsewhere: `mm_struct`, `pgd_t`, `p4d_t`, `pud_t`, `pmd_t`, `pgtbl_mod_mask`, `p?d_none()`, `p?d_offset()`, and the `__p?d_alloc()` family.

## Integration Points

Callers that modify page tables and need later cache/TLB/accounting decisions can use these wrappers to accumulate a modification mask while walking and allocating intermediate tables. The header is intended to be included by MM code that already owns the relevant page-table synchronization and wants allocation tracking without duplicating the same checks.

## Risks

The macro form of `pte_alloc_kernel_track()` has side effects on `mask`, so callers must pass a valid pointer and avoid expressions with unexpected side effects. The helpers only mark successful new allocations; they do not record already-present levels. Locking and higher-level validation remain the caller's responsibility. The upper-level helpers are absent when `CONFIG_MMU` is disabled, so users must be configuration-aware.

## Test and Build Signals

Build coverage should include `CONFIG_MMU` and folded/non-folded page-table-level configurations. Functional signals are indirect: callers should observe correct `pgtbl_mod_mask` bits when page-table levels are allocated, `NULL` on allocation failure, and unchanged masks when entries already exist.
