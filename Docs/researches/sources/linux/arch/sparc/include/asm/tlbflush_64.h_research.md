# Research: sources/linux/arch/sparc/include/asm/tlbflush_64.h

## Purpose
SPARC64 TLB batching and flush declarations for kernel and user mappings.

## Important APIs/Data Structures
- Key macros/constants: `TLB_BATCH_NR`, `global_flush_tlb_page`.
- Exported or inline entry points: `flush_tsb_kernel_range`, `flush_tsb_user`, `flush_tlb_kernel_range`, `flush_tlb_pending`, `arch_enter_lazy_mmu_mode`, `arch_flush_lazy_mmu_mode`, `arch_leave_lazy_mmu_mode`, `__flush_tlb_all`, and 4 more.
- Important data structures/types: `tlb_batch`, `mm_struct`, `vm_area_struct`.

## Control Flow
This header mainly defines how virtual addresses are split into page-table levels and how entries are encoded. The operational flow is compile-time driven: MM code uses the macros and inline helpers here to build, decode, and validate mappings without knowing the raw SPARC bit layout.

## Dependencies
- Direct includes: `<asm/mmu_context.h>`.
- Most dependencies are architectural: consumers need matching SPARC configuration, register semantics, and subsystem expectations.

## Integration Points
Its integration points are the MM fault/unmap paths, TSB flush helpers, and lazy-MMU batching hooks.

## Risks
- Most symbols here are low-level ABI or MM contracts, so even small field or bit changes can silently break assembly code or generic helpers that assume exact layouts.
- The header is macro-heavy, which increases the chance of type surprises, double evaluation, or include-order coupling if callers are not disciplined.
- There is explicit 32-bit versus 64-bit split behavior here, so parity bugs across the two variants are a realistic maintenance risk.
- MM-related mistakes here are likely to fail as boot-time hangs, translation faults, or very hard-to-debug data corruption.

## Test/Build Signals
This is a SPARC64 header with include guards and mostly compile-time surface area, so the first build signal is successful inclusion in the architecture objects that consume it.
