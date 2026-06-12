# Research: sources/linux/arch/sparc/include/asm/pgalloc_32.h

## Purpose
SPARC32 SRMMU page-table allocation helpers, including nocache allocation paths and fast pgd/pmd/pte allocation.

## Important APIs/Data Structures
- Key macros/constants: `pgd_free`, `pgd_alloc`, `pud_populate`, `pmd_free`, `__pmd_free_tlb`, `pmd_populate`, `pmd_populate_kernel`, `pte_free_kernel`, and 1 more.
- Exported or inline entry points: `srmmu_get_nocache`, `srmmu_free_nocache`, `get_pgd_fast`, `__nocache_pa`, `set_pte`, `pmd_set`, `pte_alloc_one`, `pte_free`.
- Important data structures/types: `page`, `resource`, `mm_struct`.

## Control Flow
The expected flow is allocation, population, and deferred teardown of page-table levels. Callers obtain pgd/pmd/pte storage through the exported helpers or inline allocators, fill parent entries with the populate macros, and eventually hand memory back through the matching free hooks or TLB-aware free wrappers.

## Dependencies
- Direct includes: `<linux/kernel.h>`, `<linux/sched.h>`, `<linux/pgtable.h>`, `<asm/pgtsrmmu.h>`, `<asm/vaddrs.h>`, `<asm/page.h>`.
- Several symbols are declarations only, so link-time satisfaction from other SPARC objects is required.

## Integration Points
It integrates with the Linux MM allocator, the SRMMU page-table format, and SPARC32-specific nocache virtual-address management.

## Risks
- Most symbols here are low-level ABI or MM contracts, so even small field or bit changes can silently break assembly code or generic helpers that assume exact layouts.
- The header is macro-heavy, which increases the chance of type surprises, double evaluation, or include-order coupling if callers are not disciplined.
- There is explicit 32-bit versus 64-bit split behavior here, so parity bugs across the two variants are a realistic maintenance risk.
- MM-related mistakes here are likely to fail as boot-time hangs, translation faults, or very hard-to-debug data corruption.

## Test/Build Signals
This is a SPARC32 header with include guards and mostly compile-time surface area, so the first build signal is successful inclusion in the architecture objects that consume it.
