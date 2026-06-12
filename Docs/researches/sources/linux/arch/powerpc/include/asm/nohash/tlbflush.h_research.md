# Research: sources/linux/arch/powerpc/include/asm/nohash/tlbflush.h

## Purpose
Declares and partly implements TLB flush operations for nohash MMUs, with an 8xx-specific inline implementation and generic declarations for other platforms.

## Important APIs/data structures
- Declares `flush_tlb_range()`, `flush_tlb_kernel_range()`, `local_flush_tlb_mm()`, `local_flush_tlb_page()`, `local_flush_tlb_page_psize()`, `__local_flush_tlb_page()`, `flush_tlb_mm()`, `flush_tlb_page()`, and `__flush_tlb_page()`.
- `MMU_NO_CONTEXT` marks an invalid ASID/context id.

## Control flow
On 8xx, local flushes issue inline `tlbia` or `tlbie` sequences after checking whether the mm context is valid. On non-SMP builds, global flush macros alias directly to local versions; SMP builds expect out-of-line implementations.

## Dependencies
Depends on `struct mm_struct`, `struct vm_area_struct`, `PAGE_MASK`, and the architecture's context-id field layout.

## Integration points
Called by pgtable access-flag updates, unmap paths, hugepage invalidation, and any code that changes visible translations on nohash systems.

## Risks
Flush granularity differs by platform. Using page-local invalidation where a full context flush is required, or vice versa, can cause stale translations or unnecessary performance loss.

## Test/build signals
Signals include nohash builds for 8xx and non-8xx targets, plus runtime exercise of per-page, per-mm, and kernel-range invalidation paths.
