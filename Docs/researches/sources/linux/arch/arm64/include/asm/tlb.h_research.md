# Research: sources/linux/arch/arm64/include/asm/tlb.h

## Purpose
This header implements the arm64 glue between generic `mmu_gather` teardown and the arm64 TLB invalidation primitives.

## Important APIs/data structures
Important helpers are `tlb_get_level()`, `tlb_flush(struct mmu_gather *tlb)`, and the page-table-free hooks `__pte_free_tlb()`, `__pmd_free_tlb()`, `__pud_free_tlb()`, and `__p4d_free_tlb()`.

## Control flow
`tlb_get_level()` infers a TLBI level hint from which page-table levels were cleared, returning `TLBI_TTL_UNKNOWN` if the information is ambiguous or if tables were freed. `tlb_flush()` decides whether a full-mm teardown only needs walk-cache invalidation or whether it must flush a specific range, selecting `TLBF_NOWALKCACHE` when no table pages were freed. The free hooks convert the object into a `ptdesc` and queue it for generic `mmu_gather` reclamation, with runtime guards for folded or disabled higher levels.

## Dependencies
It depends on `linux/pagemap.h`, `asm-generic/tlb.h`, and `asm/tlbflush.h` for the actual flush operations and flag definitions.

## Integration points
This is the architecture hook used by generic unmap/munmap teardown code. It also ties into page-table-level enablement from `asm/pgtable.h` through `pgtable_l4_enabled()` and `pgtable_l5_enabled()`.

## Risks
Supplying the wrong TLBI level hint can cause no invalidation at all on CPUs that honor TTL strictly. The fullmm optimization is subtle and depends on ASID allocator behavior. Page-table-free helpers must match the actual level-folding configuration.

## Test/build signals
Validation comes from unmap-heavy workloads, THP/page-table teardown, and debug of stale TLB behavior. There are no local assertions, so failures often manifest as lingering translations or page-table memory lifetime bugs.
