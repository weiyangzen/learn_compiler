# Research: sources/linux/arch/parisc/include/asm/tlbflush.h

## Purpose
Declares the PA-RISC TLB flush entry points and encodes the policy for whole-mm, range, and page invalidation.

## Important APIs/Data Structures
Key callable interfaces are `flush_tlb_all`, `flush_tlb_all_local`, `__flush_tlb_range`, `flush_tlb_mm`, `flush_tlb_page`. Important macros/constants include `_PARISC_TLBFLUSH_H`, `smp_flush_tlb_all`, `flush_tlb_range`, `flush_tlb_kernel_range`.

## Control Flow
Compile-time macros route range and kernel-range invalidations into `__flush_tlb_range()`. At runtime the main policy choice is in `flush_tlb_mm()`: current code always falls back to a whole-TLB flush instead of the older space-ID recycling path, while `flush_tlb_page()` delegates to `purge_tlb_entries()` for targeted invalidation.

## Dependencies
Direct dependencies visible in the file include `linux/mm.h`, `linux/sched.h`, `asm/mmu_context.h`. Those headers provide the register layouts, generic helpers, ABI types, or framework hooks that this file layers PA-RISC behavior on top of.

## Integration Points
The header integrates with other PA-RISC architecture code, especially low-level entry, MM, scheduling, and platform support files that include it to share constants or inline helpers.

## Risks
The fallback to whole-TLB flushing is intentionally conservative, but it trades correctness risk for performance cost. Reviving the older space-ID recycling path without solving the noted sync issues would risk user-access faults and stale translations.

## Test/Build Signals
The main build signal is successful inclusion by PA-RISC code and, where inline assembly is involved, successful assembly under the relevant 32-bit or 64-bit configuration. Runtime confidence comes from the subsystems that rely on these declarations.
