# Research: sources/linux/arch/powerpc/mm/book3s64/radix_pgtable.c

## Purpose
This is the main Book3S64 radix-MMU page-table implementation file. It builds the early radix linear map and process tables, manages section and vmemmap mappings, handles THP deposit or withdraw state, updates PTE permissions with radix-specific TLB rules, and exposes helpers for huge kernel mappings.

## Important APIs/Data Structures
- Boot and mapping setup: `radix__early_init_devtree()`, `radix__early_init_mmu()`, `radix__early_init_mmu_secondary()`, `radix_init_pgtable()`, `radix_init_partition_table()`, `radix__map_kernel_page()`.
- Memory-hotplug and vmemmap helpers: `radix__create_section_mapping()`, `radix__remove_section_mapping()`, `radix__vmemmap_create_mapping()`, `radix__vmemmap_populate()`, `vmemmap_populate_compound_pages()`, `radix__vmemmap_remove_mapping()`.
- THP and permission helpers: `radix__pmd_hugepage_update()`, `radix__pgtable_trans_huge_deposit()`, `radix__pgtable_trans_huge_withdraw()`, `radix__ptep_set_access_flags()`, `radix__ptep_modify_prot_commit()`.
- Kernel huge helpers: `pud_set_huge()`, `pmd_set_huge()`, and the matching clear or free routines.

## Control Flow
Early boot scans radix AP encodings from the device tree, initializes Book3S64 page-table geometry, builds the linear map with the largest safe page size per region, allocates the process table, installs a guard PID, and on bare metal enables LPCR radix bits plus the partition table. Runtime mapping helpers then allocate or populate kernel page tables on demand, including special sparse-vmemmap flows that prefer PMD-sized metadata backing when alignment and altmap boundaries allow it. THP support stores deposited page tables in a FIFO-style list anchored in the PMD's auxiliary storage and withdraws them when splitting or moving a huge PMD. Permission updates are radix-specific because POWER9 NMMU hardware may require invalidating the PTE and flushing TLB state before relaxing write access for coprocessor-visible mappings.

## Dependencies
- Cooperates closely with `mmu_context.c` for PID allocation and process-table semantics.
- Provides the radix side of many generic dispatch points in `pgtable.c`.
- Shares the POWER9 coprocessor-permission hazard model with `radix_hugetlbpage.c`.

## Integration Points
- `pgtable.c` delegates memory-hotplug mapping, THP deposit or withdraw, cleanup, and permission-commit operations here whenever radix mode is active.
- `hugetlbpage.c` and `radix_hugetlbpage.c` complement this file by handling hugetlb-specific flush or commit behavior at the VMA layer.
- Early boot uses the globals initialized here, such as `mmu_base_pid`, `process_tb`, and radix page-size descriptors, to make later PID switching and page-table walks possible.

## Risks
- This file spans both early-MMU-off boot code and normal runtime page-table management, so allocator assumptions change within the same implementation.
- Vmemmap optimization and compound-page deduplication are complex and alignment sensitive; small mistakes can silently mis-map `struct page` metadata.
- The POWER9 permission-relaxation workaround means some updates must invalidate and reinstall entries, so callers cannot treat radix access-flag updates as a trivial atomic OR.

## Test/Build Signals
- Boot logs print discovered radix page sizes and announce radix initialization.
- The file contains many compile-time feature splits, especially around sparsemem, memory hotplug, THP, KFENCE, and hash coexistence.
- Correctness is observable through successful early radix bring-up, section mapping or removal behavior, and absence of stale permission state when coprocessor counts are nonzero.
