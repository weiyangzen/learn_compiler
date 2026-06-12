# Research: sources/linux/arch/arm64/mm/hugetlbpage.c

## Purpose
This file provides the ARM64 HugeTLB architecture layer. It defines which huge page sizes are valid on ARM64, allocates and locates huge-page page-table entries, handles contiguous-entry break-before-make requirements, and wires ARM64 huge page sizes into generic HugeTLB initialization.

## Important APIs/Data Structures
- `arch_hugetlb_cma_order()` chooses the CMA reservation order for gigantic huge pages.
- `arch_hugetlb_migration_supported()` validates whether a given huge-page size is recognized by this architecture.
- `huge_ptep_get()`, `huge_ptep_get_and_clear()`, `huge_ptep_clear_flush()`, `huge_ptep_set_access_flags()`, `huge_ptep_set_wrprotect()` implement HugeTLB PTE lifecycle operations.
- `set_huge_pte_at()` writes huge mappings, including contiguous mappings.
- `huge_pte_alloc()` and `huge_pte_offset()` build or find huge mappings across `PUD`, `PMD`, contiguous PMD, and contiguous PTE layouts.
- `arch_make_huge_pte()` converts a base entry into the appropriate huge or contiguous form.
- Data is carried in standard MM objects: `struct mm_struct`, `struct vm_area_struct`, `struct hstate`, and raw `pte_t` values reused to represent higher-level huge entries.

## Control Flow
- Size validation starts in `__hugetlb_valid_size()` and drives CMA sizing, migration support, and boot-time registration.
- Mapping creation flows through `huge_pte_alloc()` to allocate the right level, then `set_huge_pte_at()` installs entries.
- For contiguous mappings, reads and updates first collapse per-entry dirty/young state with `huge_ptep_get()` or `get_clear_contig*()`.
- Permission changes follow break-before-make: clear the whole contiguous set, flush TLBs, then rewrite the set.
- `hugetlbpage_init()` registers supported HugeTLB hstates at `arch_initcall()` time.
- `huge_ptep_modify_prot_start()` adds an erratum-specific executable-to-non-executable flush path before the commit step.

## Dependencies
- Generic HugeTLB and MM headers: `<linux/hugetlb.h>`, `<linux/mm.h>`, `<linux/pagemap.h>`.
- ARM64 TLB and page-table helpers: `<asm/tlb.h>`, `<asm/tlbflush.h>`, `<asm/mman.h>`.
- CPU capability handling via `alternative_has_cap_unlikely(ARM64_WORKAROUND_2645198)`.

## Integration Points
- Serves generic HugeTLB code by providing ARM64 overrides for allocation, lookup, access-flag updates, and protection changes.
- Depends on ARM64 contiguous-entry semantics (`PTE_CONT`, `CONT_PTE_SIZE`, `CONT_PMD_SIZE`) and section support (`pud_sect_supported()`).
- Registers architecture huge-page sizes so global HugeTLB state creation matches the hardware page-table format.

## Risks
- Contiguous mappings are fragile: updating them without break-before-make would violate ARM requirements and can create stale translations.
- Multiple size encodings are multiplexed through `pte_t *`, so caller size mismatches can target the wrong level.
- The erratum workaround only triggers for a specific executable-permission transition case; regressions here would be subtle and CPU-specific.
- Unsupported huge sizes are mostly handled by warnings and fallbacks, so misconfiguration can survive until runtime.

## Test/Build Signals
- `BUILD_BUG_ON(HUGE_MAX_HSTATE < 4)` enforces compile-time capacity for all supported ARM64 HugeTLB sizes.
- `arch_initcall(hugetlbpage_init)` is the main boot registration signal.
- Runtime warnings include unrecognized huge-page sizes and alignment assumptions in allocation paths.
- TLB flushing paths such as `__flush_hugetlb_tlb_range()` and `flush_tlb_kernel_range()` indicate correctness depends on live mapping invalidation.
