# Research: sources/linux/arch/sparc/include/asm/tlb_64.h

## Purpose
SPARC64 TLB gather and flush hooks, including SMP-aware invalidation paths and pending-flush handling.

## Important APIs/Data Structures
- Key macros/constants: `do_flush_tlb_mm`, `do_flush_tlb_mm`, `tlb_flush`, `tlb_needs_table_invalidate`.
- Exported or inline entry points: `smp_flush_tlb_mm`, `__flush_tlb_pending`, `flush_tlb_pending`.
- Important data structures/types: `mm_struct`.

## Control Flow
This header mainly defines how virtual addresses are split into page-table levels and how entries are encoded. The operational flow is compile-time driven: MM code uses the macros and inline helpers here to build, decode, and validate mappings without knowing the raw SPARC bit layout.

## Dependencies
- Direct includes: `<linux/swap.h>`, `<linux/pagemap.h>`, `<asm/tlbflush.h>`, `<asm/mmu_context.h>`, `<asm-generic/tlb.h>`.
- Generic-header reuse is part of the contract, so behavior is inherited rather than fully local.

## Integration Points
It links generic TLB gather teardown to SPARC64-specific flush, TSB maintenance, and SMP shootdown logic.

## Risks
- Most symbols here are low-level ABI or MM contracts, so even small field or bit changes can silently break assembly code or generic helpers that assume exact layouts.
- The header is macro-heavy, which increases the chance of type surprises, double evaluation, or include-order coupling if callers are not disciplined.
- There is explicit 32-bit versus 64-bit split behavior here, so parity bugs across the two variants are a realistic maintenance risk.
- MM-related mistakes here are likely to fail as boot-time hangs, translation faults, or very hard-to-debug data corruption.

## Test/Build Signals
This is a SPARC64 header with include guards and mostly compile-time surface area, so the first build signal is successful inclusion in the architecture objects that consume it. Because it leans on `asm-generic` infrastructure, generic subsystem compile coverage is part of its effective test surface.
