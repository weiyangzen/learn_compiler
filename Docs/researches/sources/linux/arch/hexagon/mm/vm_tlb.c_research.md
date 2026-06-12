# Research: sources/linux/arch/hexagon/mm/vm_tlb.c

## Purpose
This file implements Hexagon TLB flush operations. It adapts generic Linux TLB invalidation requests to the VM or MMU primitives required by the architecture.

## Important APIs/Data Structures
The key entry points are `flush_tlb_range()`, `flush_tlb_one()`, `tlb_flush_all()`, `flush_tlb_mm()`, `flush_tlb_page()`, and `flush_tlb_kernel_range()`. There are no local complex data structures; the file is a collection of architecture hook implementations.

## Control Flow
Each generic invalidation request translates into per-address, per-range, per-mm, or global TLB invalidation sequences. The implementation chooses the smallest necessary invalidation scope where possible, with `tlb_flush_all()` serving as the broadest fallback.

## Dependencies
The file depends on generic MM and scheduler headers plus `asm/page.h`, `asm/hexagon_vm.h`, and `asm/tlbflush.h`. The actual invalidation mechanisms come from the architecture VM interface.

## Integration Points
Generic MM code reaches these hooks whenever mappings change, and `mm/init.c` establishes the page-table model they operate on. DMA, user-copy, and fault handling all rely indirectly on TLB coherence for correctness.

## Risks
Under-flushing can leave stale translations active and create security or correctness bugs, while over-flushing hurts performance. TLB semantics are tightly bound to the MMU model, so changes elsewhere in address-space handling can invalidate assumptions here.

## Test/Build Signals
The file is always built in the Hexagon MM set. Runtime signals include correct visibility of mapping changes, successful page protection updates, and absence of stale-translation anomalies after unmap or fault resolution.
