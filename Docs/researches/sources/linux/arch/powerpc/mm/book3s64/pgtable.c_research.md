# Research: sources/linux/arch/powerpc/mm/book3s64/pgtable.c

## Purpose
Provides the Book3S64-generic page-table layer shared by hash and radix MMU modes. It contains THP or huge-entry helpers, page-table fragment caching and freeing, partition-table updates, TLBIE control toggles, and generic protection computation that dispatches to the active MMU mode where needed.

## Important APIs/Data Structures
- Huge-entry helpers: `pmdp_set_access_flags()`, `pudp_set_access_flags()`, `set_pmd_at()`, `set_pud_at()`, `pmdp_invalidate()`, `pudp_invalidate()`, `pmdp_huge_get_and_clear_full()`, `pudp_huge_get_and_clear_full()`.
- Page-table allocation helpers: `pmd_fragment_alloc()`, `pmd_fragment_free()`, `pgtable_free_tlb()`, `__tlb_remove_table()`.
- Partition-table support: `mmu_partition_table_init()` and `mmu_partition_table_set_entry()`.
- Policy helpers: `mmu_cleanup_all()`, `create_section_mapping()`, `remove_section_mapping()`, `vm_get_page_prot()`, `memremap_compat_align()`.
- Global state: `mmu_psize_defs[]`, `tlbie_capable`, `tlbie_enabled`, `direct_pages_count[]`.

## Control Flow
Most runtime entry points branch on `radix_enabled()`. Memory-hotplug mapping requests dispatch to either `radix__create_section_mapping()` or `hash__create_section_mapping()`. Protection commits choose radix-specific commit helpers when necessary, otherwise they update the PTE directly. THP invalidation and get-and-clear helpers clear the leaf entry, perform the appropriate TLB flush for non-fullmm cases, and return the old entry to callers. The partition-table functions allocate the table at boot, write new entries, and flush the prior translation mode for the LPID if required. Separate from that, page-table fragment helpers maintain small caches in `mm->context` and feed the generic TLB RCU teardown path.

## Dependencies
- Dispatches to `hash_pgtable.c`, `hash_utils.c`, and `radix_pgtable.c` depending on the active MMU mode.
- Shares page-size definitions with both hash and radix initialization code.
- Cooperates with `mmu_context.c` because fragment caches live in `mm->context`.

## Integration Points
- `vm_get_page_prot()` is the common place where pkey bits from `pkeys.c` are folded into Book3S64 PTE permissions.
- `mmu_cleanup_all()` is part of kexec or shutdown sequencing and calls into either hash or radix MMU cleanup backends.
- Debugfs setup exposes `tlbie_enabled`, giving operators a runtime toggle when TLB broadcast invalidation is supported.

## Risks
- The file abstracts over two materially different MMU implementations, so incorrect mode dispatch would create subtle architecture bugs.
- Partition-table updates interact with ultravisor and guest nesting semantics; the previous translation mode determines the needed flush behavior.
- Fragment-cache reference counting and encoded table-index freeing rely on exact bit packing in the TLB removal path.

## Test/Build Signals
- Several symbols are exported, including `mmu_psize_defs`, `tlbie_capable`, `memremap_compat_align`, and `vm_get_page_prot`.
- `arch_initcall(pgtable_debugfs_setup)` creates a runtime visibility point for TLB invalidation policy.
- Build and runtime behavior vary with transparent hugepage, memory-hotplug, procfs, debugfs, and radix broadcast TLBIE configuration.
