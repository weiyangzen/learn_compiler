# Research: sources/linux/arch/arm64/include/asm/hugetlb.h

## Purpose
Defines arm64 hugepage helpers for migration support, huge PTE operations, MTE-related hugepage flag clearing, and size-aware hugepage TLB flushing.

## Important APIs/Data Structures
- Functions and entry points: `arch_clear_hugetlb_flags`, `__flush_hugetlb_tlb_range`, `flush_hugetlb_tlb_range`, `arch_hugetlb_migration_supported`, `arch_make_huge_pte`, `set_huge_pte_at`, `huge_ptep_set_access_flags`, `huge_ptep_get_and_clear`, ....
- Important macros/constants: `__ASM_HUGETLB_H`, `arch_hugetlb_migration_supported`, `arch_clear_hugetlb_flags`, `arch_make_huge_pte`, `__HAVE_ARCH_HUGE_SET_HUGE_PTE_AT`, `__HAVE_ARCH_HUGE_PTEP_SET_ACCESS_FLAGS`, `__HAVE_ARCH_HUGE_PTEP_GET_AND_CLEAR`, `__HAVE_ARCH_HUGE_PTEP_SET_WRPROTECT`, `__HAVE_ARCH_HUGE_PTEP_CLEAR_FLUSH`, `__HAVE_ARCH_HUGE_PTE_CLEAR`, ....

## Control Flow
Most functions are declarations to MM code, but the inline parts clear architecture-private folio flags and choose the correct TLB flush granularity from the hugepage stride.

## Dependencies
- Direct header dependencies: `<asm/cacheflush.h>`, `<asm/mte.h>`, `<asm/page.h>`, `<asm-generic/hugetlb.h>`.
- Configuration gates visible in this file: `CONFIG_ARCH_ENABLE_HUGEPAGE_MIGRATION`, `CONFIG_ARM64_MTE`.
- Delegates part of the contract to shared `asm-generic` infrastructure rather than reimplementing it locally.

## Integration Points
Sits on the boundary between the generic hugetlb layer and arm64 page-table/TLB operations.

## Risks
Hugepage bugs often appear only at scale. Wrong flush granularity or forgotten MTE flag cleanup can break memory isolation or tagging on huge mappings.

## Test/Build Signals
This is a header-only contract, so the main build signal is successful inclusion and use by arm64 translation units rather than a standalone test target. Configuration gating is visible through `CONFIG_ARCH_ENABLE_HUGEPAGE_MIGRATION`, `CONFIG_ARM64_MTE`, so meaningful coverage depends on building the relevant arm64 configurations.
