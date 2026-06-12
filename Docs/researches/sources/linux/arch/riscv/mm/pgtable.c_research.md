# Research: sources/linux/arch/riscv/mm/pgtable.c

## Purpose
This file provides small but important RISC-V page-table operations that generic MM code expects the architecture to supply. It covers access-flag updates, accessed-bit clearing, folded-table accessors for variable page-table depth, huge-vmap helpers, transparent hugepage invalidation helpers, and shadow-stack-aware write-enablement.

## Important APIs/Data Structures
The exported functions are the main API surface: `ptep_set_access_flags()`, `ptep_test_and_clear_young()`, `pud_offset()`, `p4d_offset()`, huge-vmap helpers like `pud_set_huge()` and `pmd_set_huge()`, free helpers like `pud_free_pmd_page()` and `pmd_free_pte_page()`, THP helpers `pmdp_collapse_flush()` and `pudp_invalidate()`, and write helpers `pte_mkwrite()`/`pmd_mkwrite()`. The code works directly on `pte_t`, `pmd_t`, `pud_t`, `p4d_t`, and `vm_area_struct`.

## Control Flow
`ptep_set_access_flags()` special-cases CPUs with the `SVVPTC` extension by eagerly flushing the page TLB when an entry changes; otherwise it updates the entry and relies on later `update_mmu_cache()`. `ptep_test_and_clear_young()` checks the accessed bit and atomically clears it. On 64-bit builds, `pud_offset()` and `p4d_offset()` either follow real upper-level tables or treat them as folded into the lower level depending on `pgtable_l4_enabled` and `pgtable_l5_enabled`. Huge-vmap helpers either install leaf entries, clear them if they are leaves, or free subordinate page-table pages after a kernel-range TLB flush. THP collapse and invalidate paths explicitly flush broad enough TLB scope because the page-table level changes from non-leaf to leaf or vice versa.

## Dependencies
The file depends on architecture page-table macros from `<linux/pgtable.h>` and `<asm/pgalloc.h>`, TLB flush helpers, huge-vmap/THP configuration guards, and RISC-V CPU feature detection for `SVVPTC`. The shadow-stack write helpers depend on VM flags such as `VM_SHADOW_STACK`.

## Integration Points
Generic MM, THP, huge-vmap, reclaim/aging, and shadow-stack code all route through these helpers. Because several functions are exported with `EXPORT_SYMBOL_GPL`, they also serve loadable components that need the architecture-specific page-table interfaces.

## Risks
Most risks come from stale translations when page-table level or access semantics change. The file contains explicit commentary about when a local address-specific flush is insufficient, especially for THP collapse. Folded-table accessors must match the runtime page-table-level configuration exactly or the rest of MM will walk the wrong memory as page tables.

## Test/Build Signals
Feature switches include `CONFIG_64BIT`, `CONFIG_HAVE_ARCH_HUGE_VMAP`, and `CONFIG_TRANSPARENT_HUGEPAGE`. Exported symbols and the presence of THP/huge-vmap call paths are the main integration signals. Runtime validation comes from correct accessed-bit aging, THP transitions, vmalloc huge mappings, and shadow-stack write behavior.
