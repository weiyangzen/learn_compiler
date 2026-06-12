# Research: sources/linux/arch/arm/mm/tlb-fa.S

## Purpose
This file implements range-based TLB invalidation for Faraday ARMv4-style CPUs with a unified TLB, write buffer, and branch target buffer.

## Important APIs/Data Structures
- Exports `fa_flush_user_tlb_range` and `fa_flush_kern_tlb_range`.
- Uses `vma_vm_mm`, `act_mm`, and page-size macros from assembler support to compare the target VMA against `current->active_mm` and step through page-aligned addresses.
- Relies on Faraday-specific `fa_tlb_flags` integration via the function table defined in [`sources/linux/arch/arm/mm/tlb.c`](/home/sansha-2/Github/learn_compiler/sources/linux/arch/arm/mm/tlb.c).

## Control Flow
- User-range flushing first checks whether the VMA belongs to the active address space; if not, it returns without doing work.
- Both user and kernel paths drain the write buffer, align start addresses down to page granularity, invalidate each unified TLB entry in a loop, then issue a final barrier. The kernel path also flushes prefetch state.

## Dependencies
- Includes ARM assembler helpers, `<asm/tlbflush.h>`, and local macros from `proc-macros.S`.
- Built only when the Faraday TLB backend is selected.

## Integration Points
- Wired into `struct cpu_tlb_fns fa_tlb_fns` in [`sources/linux/arch/arm/mm/tlb.c`](/home/sansha-2/Github/learn_compiler/sources/linux/arch/arm/mm/tlb.c).
- Invoked by higher-level ARM TLB flush code through that function table rather than direct symbol references.

## Risks
- Correctness depends on flushing only the active user MM and on exact page alignment before CP15 invalidation.
- Missing barriers or prefetch flushes can lead to stale translations or stale instruction fetch.
- Hardware-specific assumptions about unified TLB behavior limit portability.

## Test/Build Signals
- Build signal is successful assembly when `CONFIG_CPU_TLB_FA` is enabled.
- Runtime evidence is correct page unmap/remap behavior on Faraday-class CPUs with no stale translations.
- No dedicated tests are present.

