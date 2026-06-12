# Research: sources/linux/arch/sparc/mm/tlb.c

## Purpose
Implements SPARC64 lazy-MMU TLB batching and transparent-hugepage-related TLB accounting on top of the architecture's TSB and TLB primitives.

## Important APIs/Data Structures
- Public hooks: `flush_tlb_pending()`, `arch_enter_lazy_mmu_mode()`, `arch_flush_lazy_mmu_mode()`, `arch_leave_lazy_mmu_mode()`, `tlb_batch_add()`, `set_pmd_at()`, `pmdp_invalidate()`, `pgtable_trans_huge_deposit()`, and `pgtable_trans_huge_withdraw()`.
- Central data structure: per-CPU `struct tlb_batch` with batched virtual addresses and one `mm_struct` owner.

## Control Flow
- Lazy-MMU mode disables preemption, accumulates page invalidations in the per-CPU batch, and flushes them with `flush_tlb_pending()` when the batch fills or the mode exits.
- `tlb_batch_add()` also triggers dcache flushes for dirty file-backed mappings when aliasing rules require it.
- THP paths update `mm->context` counters and batch invalidations when PMDs change or split.

## Dependencies
- Depends on TSB helpers from `tsb.c`, low-level flush hooks from `asm/tlbflush.h`, and generic MM/THP helpers.
- Includes KUnit export visibility for the lazy-MMU entry points.

## Integration Points
- Bridges generic Linux TLB gather/THP code with SPARC64-specific TSB invalidation and hardware TLB flush implementations.

## Risks
- Correctness depends on batch ownership, context validity, and hugepage-shift tracking staying in sync.
- Bugs here can manifest as stale translations only under lazy-MMU or THP-heavy workloads, which are hard to diagnose.

## Test/Build Signals
- KUnit visibility exports show these paths are exercised by lazy-MMU tests.
- Runtime signals include correct THP split behavior and absence of stale TSB/TLB translations under batched unmap workloads.
