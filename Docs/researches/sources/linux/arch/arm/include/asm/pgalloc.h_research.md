# Research: sources/linux/arch/arm/include/asm/pgalloc.h

## Purpose
Provides ARM page-table allocation and population helpers that connect generic MM code to ARM descriptor formats and TLB or cache maintenance.

## Important APIs/Data Structures
- Functions and inline entry points exposed here include `pud_populate`, `pgd_free`, `clean_pte_table`.
- There are no major C structure definitions in this header; the main API surface is encoded in constants and macros.
- Notable macros or constants include `_ASMARM_PGALLOC_H`, `_PAGE_USER_TABLE`, `_PAGE_KERNEL_TABLE`, `PGD_SIZE`, `pmd_alloc_one`, `pmd_free`, `pud_populate`, `__HAVE_ARCH_PTE_ALLOC_ONE_KERNEL`, and 3 more.
- Extern symbols referenced or declared here include `user_pmd_table`, `pgd_alloc`, `pgd_free`.

## Control Flow
- Compile-time control flow is heavily shaped by `CONFIG_MMU`, `CONFIG_ARM_LPAE`, `CONFIG_KASAN`, `CONFIG_HIGHPTE`, which means different ARM build profiles see different declarations, stubs, or inline paths.
- Runtime behavior is thin in the header itself: helpers such as `pud_populate`, `pgd_free`, `clean_pte_table` mostly compute simple values inline or forward work to out-of-line implementations.
- Inline loop or retry logic is present, so correctness depends on the surrounding synchronization rules and on hardware state eventually changing as expected.

## Dependencies
- Direct includes are `linux/pagemap.h`, `asm/domain.h`, `asm/pgtable-hwdef.h`, `asm/processor.h`, `asm/cacheflush.h`, `asm/tlbflush.h`, `asm-generic/pgalloc.h`.
- Build-time dependencies are dominated by ARM feature flags such as `CONFIG_MMU`, `CONFIG_ARM_LPAE`, `CONFIG_KASAN`, `CONFIG_HIGHPTE`.

## Integration Points
- Integration sits in the ARM memory-management pipeline, from early page-table construction through runtime mapping, fault, and cache-maintenance paths.
- Key integration hooks visible in this file are `user_pmd_table`, `pgd_alloc`, `pgd_free`, `pud_populate`, `clean_pte_table`; matching implementations or consumers elsewhere in the ARM tree are required for the contract to matter at runtime.

## Risks
- Address-space interpretation is sensitive here; mixing physical, virtual, DMA, or MMIO addresses incorrectly would produce subtle breakage.
- Multiple `CONFIG_*` forks increase the chance of stale stubs, untested branches, or architecture-specific build regressions.

## Test/Build Signals
- Header guard `_ASMARM_PGALLOC_H` is the first inclusion-sanity signal for the file.
- Compile-time or debug-oriented safety markers present here include `BUG`.
- There are 4 distinct `CONFIG_*` references in the file, which makes multi-config build coverage more important than unit-style testing.
