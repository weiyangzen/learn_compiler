# Research: sources/linux/arch/mips/include/asm/tlbflush.h

## Purpose
Publishes the local and SMP-visible MIPS TLB flush APIs and aliases some generic names to arch implementations. It is the public surface between core MM invalidation logic and MIPS TLB mechanics.

## Important APIs/Data Structures
Callable surface: `local_flush_tlb_all`, `local_flush_tlb_range`, `local_flush_tlb_kernel_range`, `local_flush_tlb_page`, `local_flush_tlb_one`, `flush_tlb_all`, `flush_tlb_mm`, `flush_tlb_range`, `flush_tlb_kernel_range`, `flush_tlb_page`. Key structs: `struct vm_area_struct`, `struct mm_struct`. Prominent macros/constants: `flush_tlb_all`, `flush_tlb_mm`, `flush_tlb_range`, `flush_tlb_kernel_range`, `flush_tlb_page`, `flush_tlb_one`.

## Control Flow
Most runtime control is in the implementations, but the header fixes the flush granularity options: whole machine, `mm`, range, kernel range, single page, and single entry. Macros bind generic flush names to these MIPS routines.

## Dependencies
Direct dependencies: `linux/mm.h`, `asm/mmu_context.h`. These includes show whether the header is binding to generic kernel helpers, other MIPS arch contracts, or exported uapi definitions.

## Integration Points
Used by generic MM, page-table teardown/update code, and architecture-specific invalidation paths. Depends on `mm_struct`, `vm_area_struct`, and MMU context code.

## Risks
High. Under-flushing yields stale translations; over-flushing hurts performance and SMP scalability.

## Test/Build Signals
Build behavior depends on `CONFIG_SMP`. Extern or inline entry points exposed here include `local_flush_tlb_all`, `local_flush_tlb_range`, `local_flush_tlb_kernel_range`, `local_flush_tlb_page`, `local_flush_tlb_one`, `flush_tlb_all`, `flush_tlb_mm`, `flush_tlb_range`.
