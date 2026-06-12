# Research: sources/linux/include/linux/pgtable.h

## Purpose
`pgtable.h` supplies generic Linux MM page-table helper APIs layered above architecture-specific `<asm/pgtable.h>`. It normalizes page-table indexing, traversal, PTE/PMD/PUD updates, lazy MMU batching, transparent huge page helpers, and architecture fallback hooks for code that manipulates process and kernel address spaces.

## Important APIs/Data Structures
- Page-table index and traversal helpers include `pte_index()`, `pmd_index()`, `pud_index()`, `pgd_index()`, `pgd_offset()`, `pgd_offset_k()`, `pmd_off()`, `pmd_off_k()`, and `virt_to_kpte()`.
- PTE mapping helpers include `pte_offset_kernel()`, `__pte_map()`, `pte_unmap()`, and `pte_free_defer()`, with highmem PTE support under `CONFIG_HIGHPTE`.
- Lazy MMU APIs are `lazy_mmu_mode_enable()`, `lazy_mmu_mode_disable()`, `lazy_mmu_mode_pause()`, and `lazy_mmu_mode_resume()`, backed by `current->lazy_mmu_state` when `CONFIG_ARCH_HAS_LAZY_MMU_MODE` is enabled.
- Update helpers include `set_ptes()`, `set_pte_at()`, `ptep_get()`, `ptep_get_and_clear()`, `ptep_clear()`, `clear_young_dirty_ptes()`, `get_and_clear_ptes()`, `clear_ptes()`, `clear_not_present_full_ptes()`, `wrprotect_ptes()`, `clear_flush_young_ptes()`, and `test_and_clear_young_ptes()`.
- Huge page helpers include `pmdp_huge_get_and_clear()`, `pudp_huge_get_and_clear()`, `pmdp_set_wrprotect()`, `pudp_set_wrprotect()`, `pmdp_collapse_flush()`, `pgtable_trans_huge_deposit()`, `pgtable_trans_huge_withdraw()`, `pmdp_invalidate()`, and `pmdp_invalidate_ad()`.

## Control Flow
Generic page-table walkers compute per-level offsets from the virtual address, accounting for folded levels by returning index zero. PTE mutation helpers typically read the current entry, apply architecture-safe clear or set operations, call page-table check hooks, then advance `ptep` and `addr` in loops for batched folio mappings. Lazy MMU flow increments an enable counter, enters architecture lazy mode on the outermost enable, flushes or leaves lazy state on disable, and uses pause/resume counters to temporarily force architectural state visible across nested regions.

## Dependencies
This header depends directly on `linux/pfn.h`, `asm/pgtable.h`, `linux/mm_types.h`, `linux/bug.h`, `linux/errno.h`, `asm-generic/pgtable_uffd.h`, and `linux/page_table_check.h`. It assumes architecture definitions for page-table types, shifts, folding markers, `set_pte()`, `pte_clear()`, `pmd_page()`, `pmd_page_vaddr()`, access-bit helpers, and TLB/cache hooks.

## Integration Points
It is a central contract between generic MM code and architecture MM implementations. Fault handling, GUP, rmap, mprotect, swap, THP collapse/split, userfaultfd write-protect, and kernel mapping code call these helpers while architectures override selected operations with `__HAVE_ARCH_*` macros or direct macro definitions.

## Risks
The main risk is violating locking, atomicity, or TLB ordering assumptions: many batched helpers require the page-table lock, same-PMD ranges, and same-folio contiguous mappings. Lockless reads have architecture-specific ordering requirements, especially with split low/high PTE loads. Incorrect lazy MMU nesting can expose stale page-table writes or miss required flushes. Fallback implementations sometimes use `BUILD_BUG()` when a feature such as THP is disabled, so callers must honor configuration gates.

## Test/Build Signals
Build coverage is mostly through architecture `allyesconfig`/`defconfig` combinations because this header is heavily conditional. Useful signals include MM selftests, THP tests, userfaultfd tests, GUP stress tests, swap tests, page-table-check enabled boots, and architecture builds that validate `CONFIG_PGTABLE_LEVELS` against folded page-table definitions.
