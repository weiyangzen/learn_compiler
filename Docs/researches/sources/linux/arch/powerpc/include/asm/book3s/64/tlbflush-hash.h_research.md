# Research: sources/linux/arch/powerpc/include/asm/book3s/64/tlbflush-hash.h

## Purpose
Declares and partially implements PPC64 hash-MMU TLB flush batching. It gives hash mode a lazy-MMU batching structure and the entry points needed to flush pending hashed translations.

## Important APIs/Data Structures
Important pieces are `PPC64_TLB_BATCH_NR`, `struct ppc64_tlb_batch`, per-CPU `ppc64_tlb_batch`, `__flush_tlb_pending()`, `arch_enter_lazy_mmu_mode()`, `arch_flush_lazy_mmu_mode()`, `arch_leave_lazy_mmu_mode()`, `hash__tlbiel_all()`, `flush_hash_page/range/hugepage()`, `hash__tlb_flush()`, and the private PCI mapping helper `__flush_hash_table_range()`.

## Control Flow
Lazy MMU mode disables preemption in hash mode, accumulates pending VPN/PTE pairs in the per-CPU batch, flushes them when the batch is drained or the mode ends, and no-ops entirely when radix mode is active. Config also hides the PCI private range flush helper when hash MMU support is absent.

## Dependencies
Depends on percpu support, `real_pte_t`, `radix_enabled()` checks, and out-of-line hash flush implementations. It also assumes callers respect the lazy MMU enter/leave protocol.

## Integration Points
Used by PPC64 MM code that wants to batch TLB/hash invalidations while editing many PTEs. It also exposes a private helper for PCI IO mapping code to invalidate hash table ranges directly.

## Risks
Batching introduces ordering and preemption hazards: leaving lazy mode without flushing would strand stale translations. The dual-mode no-op behavior also means callers must understand that batching matters only in hash mode.

## Test/Build Signals
Build signals are successful compilation with percpu and hash-MMU support. Runtime signals are correct batched unmap/protection-change behavior and no stale translations after large page-table updates.
