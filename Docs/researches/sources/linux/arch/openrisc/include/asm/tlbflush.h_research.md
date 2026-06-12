# Research: sources/linux/arch/openrisc/include/asm/tlbflush.h

## Purpose
Defines the OpenRISC TLB flush API, including local and SMP-aware variants used by MM, page-fault, and cache-maintenance code.

## Important APIs/Data Structures
- functions: `flush_tlb`, `flush_tlb_kernel_range`
- declarations: `local_flush_tlb_all`, `local_flush_tlb_mm`, `local_flush_tlb_page`, `local_flush_tlb_range`, `flush_tlb_all`, `flush_tlb_mm`, `flush_tlb_page`, `flush_tlb_range`
- data structures/types: `struct TLBs`, `struct mm_struct`, `struct vm_area_struct`
- macros/constants: `__ASM_OPENRISC_TLBFLUSH_H`, `flush_tlb_all`, `flush_tlb_mm`, `flush_tlb_page`, `flush_tlb_range`

## Control Flow
The header mostly establishes compile-time contracts first, then exposes inline helpers and declarations such as flush_tlb, flush_tlb_kernel_range for later C or assembly users.

## Dependencies
- Direct includes: `linux/mm.h`, `asm/processor.h`, `asm/current.h`, `linux/sched.h`

## Integration Points
- Consumed by neighboring architecture code through entry points such as `flush_tlb`, `flush_tlb_kernel_range`.
- Included from OpenRISC C or assembly sources that need exact constants, layouts, or helper signatures.

## Risks
Headers like this are easy to treat as inert, but small constant or inline-helper changes can silently desynchronize assembly, C, and userspace assumptions.

## Test/Build Signals
Build confidence mostly comes from inclusion by the architecture sources that consume these declarations and from successful compilation of those users.
