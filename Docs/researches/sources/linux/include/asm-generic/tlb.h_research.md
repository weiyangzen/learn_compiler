# Research: sources/linux/include/asm-generic/tlb.h

## Purpose
Implements the generic MMU gather/TLB invalidation batching layer used by unmap, munmap, and page-table freeing paths.

## Important APIs/Data Structures
- Inline functions: `__tlb_remove_table`, `tlb_remove_table`, `tlb_needs_table_invalidate`, `tlb_remove_table_sync_rcu`, `tlb_delay_rmap`, `__tlb_adjust_range`, `__tlb_reset_range`, `defined`, `tlb_flush`, `tlb_update_vma_flags`, `tlb_flush_mmu_tlbonly`, `tlb_remove_page_size`, `tlb_remove_page`, `tlb_remove_ptdesc`, `tlb_change_page_size`, `tlb_get_unmap_shift`, `tlb_get_unmap_size`, `tlb_start_vma`, and 13 more.
- Macros and aliases: `nmi_uaccess_okay()`, `MAX_TABLE_BATCH`, `tlb_needs_table_invalidate()`, `MMU_GATHER_BUNDLE`, `MAX_GATHER_BATCH`, `MAX_GATHER_BATCH_COUNT`, `tlb_delay_rmap(tlb)`, `tlb_delay_rmap(tlb)`, `tlb_remove_tlb_entry(tlb, ptep, address)`, `tlb_remove_huge_tlb_entry(h, tlb, ptep, address)`, `__tlb_remove_pmd_tlb_entry(tlb, pmdp, address)`, `tlb_remove_pmd_tlb_entry(tlb, pmdp, address)`, `__tlb_remove_pud_tlb_entry(tlb, pudp, address)`, `tlb_remove_pud_tlb_entry(tlb, pudp, address)`, `pte_free_tlb(tlb, ptep, address)`, `pmd_free_tlb(tlb, pmdp, address)`, `pud_free_tlb(tlb, pudp, address)`, `p4d_free_tlb(tlb, pudp, address)`.
- Data declarations: struct `mmu_table_batch`, struct `rcu_head`, struct `ptdesc`, struct `ptdesc`, struct `mmu_gather_batch`, struct `mmu_gather_batch`, struct `encoded_page`, struct `mmu_gather`, 3 extern declaration(s).

## Control Flow
Callers enter through the inline helpers (`__tlb_remove_table()`, `tlb_remove_table()`, `tlb_needs_table_invalidate()`, `tlb_remove_table_sync_rcu()`, `tlb_delay_rmap()`, `__tlb_adjust_range()`, `__tlb_reset_range()`, `defined()`...); those helpers usually reduce to arithmetic on arguments, architecture hook calls, or fallback macros at compile time. Configuration branches visible here include `CONFIG_HAVE_ARCH_TLB_REMOVE_TABLE`, `CONFIG_HUGETLB_PMD_PAGE_TABLE_SHARING`, `CONFIG_MMU`, `CONFIG_MMU_GATHER_MERGE_VMAS`, `CONFIG_MMU_GATHER_NO_FLUSH_CACHE`, `CONFIG_MMU_GATHER_NO_GATHER`, `CONFIG_MMU_GATHER_NO_RANGE`, `CONFIG_MMU_GATHER_PAGE_SIZE`, `CONFIG_MMU_GATHER_RCU_TABLE_FREE`, `CONFIG_MMU_GATHER_TABLE_FREE` and 1 more. Architecture-provided symbols can short-circuit defaults through guards such as `CONFIG_HAVE_ARCH_TLB_REMOVE_TABLE`, `CONFIG_MMU_GATHER_NO_FLUSH_CACHE`, `CONFIG_MMU_GATHER_NO_GATHER`, `huge_pmd_needs_flush`, `nmi_uaccess_okay`, `p4d_free_tlb`, `pmd_free_tlb`, `pte_free_tlb`.

## Dependencies
- Includes: `<linux/mmu_notifier.h>`, `<linux/swap.h>`, `<linux/hugetlb_inline.h>`, `<asm/tlbflush.h>`, `<asm/cacheflush.h>`.
- Configuration symbols: `CONFIG_HAVE_ARCH_TLB_REMOVE_TABLE`, `CONFIG_HUGETLB_PMD_PAGE_TABLE_SHARING`, `CONFIG_MMU`, `CONFIG_MMU_GATHER_MERGE_VMAS`, `CONFIG_MMU_GATHER_NO_FLUSH_CACHE`, `CONFIG_MMU_GATHER_NO_GATHER`, `CONFIG_MMU_GATHER_NO_RANGE`, `CONFIG_MMU_GATHER_PAGE_SIZE`, `CONFIG_MMU_GATHER_RCU_TABLE_FREE`, `CONFIG_MMU_GATHER_TABLE_FREE`, `CONFIG_SMP`.

## Integration Points
It integrates with the memory-management core and architecture page-table code, so compile-time configuration selects much of the behavior. Integration is mainly through external definitions supplied by architecture or core kernel object files, macro aliases consumed by generic kernel headers, inline APIs compiled into call sites. Consumers depend on the exact symbol names and on whether architecture headers define overrides before this file is included.

## Risks
- Memory ordering and concurrency semantics are part of the ABI; replacing an atomic, barrier, or interrupt-state operation with a plain access can introduce races that tests may only expose under SMP or preemption stress.
- I/O accessor changes can break device drivers through wrong ordering, address-space translation, endian conversion, or resource lifetime assumptions.
- MM and page-table fallbacks are highly configuration-sensitive; an apparently no-op helper may be correct only for cache-coherent or folded-page-table architectures.
- ABI and user-access helpers must preserve type width, sign extension, and fault-return behavior for both native and compat tasks.

## Test/Build Signals
- Primary validation is compile coverage under architectures that include this asm-generic header, with both default fallback and architecture-override configurations where applicable.
- Build matrices should toggle visible configuration branches such as `CONFIG_HAVE_ARCH_TLB_REMOVE_TABLE`, `CONFIG_HUGETLB_PMD_PAGE_TABLE_SHARING`, `CONFIG_MMU`, `CONFIG_MMU_GATHER_MERGE_VMAS`, `CONFIG_MMU_GATHER_NO_FLUSH_CACHE`, `CONFIG_MMU_GATHER_NO_GATHER` and 5 more.
- MM selftests, hugepage/userfaultfd tests, and boot-time page-table initialization exercise the relevant paths.
