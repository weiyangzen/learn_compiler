# Research: sources/linux/arch/arm64/include/asm/pgtable.h

## Purpose
This is the main arm64 page-table operations header. It binds raw descriptor layouts, arm64-specific barrier rules, contiguous-PTE handling, huge-page helpers, swap encoding, protection updates, and TLB interaction into the API expected by the generic Linux MM subsystem.

## Important APIs/data structures
Key exported helpers include address-space limits like `VMALLOC_START`/`VMALLOC_END`, low-level entry conversion helpers such as `__pte_to_phys()`, `pfn_pte()`, and `pte_pgprot()`, state predicates like `pte_present()`, `pte_dirty()`, `pte_accessible()`, and `pte_access_permitted()`, mutation helpers such as `pte_mkwrite_novma()`, `pte_wrprotect()`, `pte_mkinvalid()`, and `__set_pte()`, and batched setters like `__set_ptes_anysz()` / `set_ptes()`. It also defines higher-level page-table navigation (`pmd_offset`, `pud_page_paddr`, `pgtable_l4_enabled()`, `pgtable_l5_enabled()`), contpte interfaces under `CONFIG_ARM64_CONTPTE`, swap-entry encoding macros, and architecture hooks like `ptep_modify_prot_start/commit`.

## Control flow
The file’s runtime flow centers on safe page-table mutation. `queue_pte_barriers()` either emits barriers immediately or defers them with `TIF_LAZY_MMU_PENDING`. Access checks optionally consult protection overlay state through `por_el0_allows_pkey()`. PTE setters route through debug safety checks, cache/tag synchronization, and sometimes contiguous-range fold/unfold logic. Multi-size operations (`PAGE_SIZE`, `PMD_SIZE`, `PUD_SIZE`) share common helpers via `__set_ptes_anysz()` and `__ptep_get_and_clear_anysz()`. When `CONFIG_ARM64_CONTPTE` is enabled, public APIs first unfold existing contiguous ranges if necessary, then refold when alignment and folio conditions allow.

## Dependencies
The header relies on `asm/pgtable-prot.h` and `asm/pgtable-hwdef.h` for bit definitions, `asm/tlbflush.h` for flush primitives, `asm/por.h` for protection overlay checks, `asm/mte.h` for tag synchronization, `linux/page_table_check.h` for debug validation, and generic MM state in `linux/mm_types.h` and `linux/sched.h`. It also assumes helper types from `asm/pgtable-types.h` and page-table layout knowledge from `asm/memory.h`.

## Integration points
This is the arm64 implementation surface presented to generic MM code: fork/COW, fault handling, THP, hugetlb, NUMA balancing, swap, MTE, KVM stage-2 setup, and TLB-gather teardown all rely on it. `asm/tlb.h` and `asm/tlbflush.h` are tightly coupled to the flush expectations documented here. `asm/pkeys.h`, `asm/por.h`, and PIE/POE support feed into `pte_access_permitted()`. Debug VM, page-table check, and tag-sync code all hook into its setters and clearers.

## Risks
This is one of the highest-risk headers in the group because small semantic changes can produce silent MM corruption. Barrier ordering around valid-kernel PTE installation is subtle. The `present-invalid` encoding is reused for `PROT_NONE` and non-leaf invalidation, so predicates must distinguish those cases carefully. Contiguous-PTE folding/unfolding has correctness and TLB-ordering constraints. The build-time `BUILD_BUG()` stubs for impossible helpers protect some invalid configurations, but runtime bugs here typically become data corruption, stale TLB access, unexpected faults, or broken MTE/tag behavior.

## Test/build signals
There are several built-in correctness signals: `VM_WARN_ONCE()` checks for unsafe attribute changes, `VM_WARN_ON()` checks for impossible page-size cases or HAFT misuse, `BUILD_BUG_ON` guards swap encoding capacity, and compile-time level-folding logic protects invalid intermediate-level use. Practical validation comes from booting multiple page-size/LPA2/MTE/THP/CONTPTE configs, running fork/COW and mprotect-heavy workloads, KVM tests, page-fault tests, `page_table_check`, and any debug VM instrumentation. Failures usually surface under memory-management stress rather than isolated unit tests.
