# Research: sources/linux/arch/sparc/include/asm/tlbflush_32.h

## Purpose
SPARC32 TLB flush macros layered over the cache/TLB operations exported by the 32-bit MMU code.

## Important APIs/Data Structures
- Key macros/constants: `flush_tlb_all`, `flush_tlb_mm`, `flush_tlb_range`, `flush_tlb_page`.
- Exported or inline entry points: `flush_tlb_all`.

## Control Flow
This header mainly defines how virtual addresses are split into page-table levels and how entries are encoded. The operational flow is compile-time driven: MM code uses the macros and inline helpers here to build, decode, and validate mappings without knowing the raw SPARC bit layout.

## Dependencies
- Direct includes: `<asm/cachetlb_32.h>`.
- Most dependencies are architectural: consumers need matching SPARC configuration, register semantics, and subsystem expectations.

## Integration Points
Its integration points are the subsystems named by its includes and externs: other SPARC architecture code includes this header to share one low-level contract instead of duplicating register layouts or helper prototypes.

## Risks
- Most symbols here are low-level ABI or MM contracts, so even small field or bit changes can silently break assembly code or generic helpers that assume exact layouts.
- The header is macro-heavy, which increases the chance of type surprises, double evaluation, or include-order coupling if callers are not disciplined.
- There is explicit 32-bit versus 64-bit split behavior here, so parity bugs across the two variants are a realistic maintenance risk.

## Test/Build Signals
This is a SPARC32 header with include guards and mostly compile-time surface area, so the first build signal is successful inclusion in the architecture objects that consume it.
