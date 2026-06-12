# Research: sources/linux/arch/openrisc/mm/tlb.c

## Purpose
Implements OpenRISC TLB invalidation primitives and MM context switching.

## Important APIs/Data Structures
- functions: `local_flush_tlb_all`, `local_flush_tlb_page`, `local_flush_tlb_range`, `local_flush_tlb_mm`, `switch_mm`, `init_new_context`, `destroy_context`
- data structures/types: `struct vm_area_struct`, `struct mm_struct`, `struct passed`, `struct task_struct`
- macros/constants: `NO_CONTEXT`, `NUM_DTLB_SETS`, `NUM_ITLB_SETS`, `DTLB_OFFSET`, `ITLB_OFFSET`, `have_dtlbeir`, `have_itlbeir`, `flush_dtlb_page_eir`, `flush_dtlb_page_no_eir`, `flush_itlb_page_eir`

## Control Flow
Runtime flow is split between targeted invalidation helpers, whole-address-space flushes, and context-switch hooks such as `switch_mm` that decide when a CPU must switch or invalidate TLB state.

## Dependencies
- Direct includes: `linux/sched.h`, `linux/kernel.h`, `linux/errno.h`, `linux/string.h`, `linux/types.h`, `linux/ptrace.h`, `linux/mman.h`, `linux/mm.h`

## Integration Points
- Consumed by neighboring architecture code through entry points such as `local_flush_tlb_all`, `local_flush_tlb_page`, `local_flush_tlb_range`, `local_flush_tlb_mm`, `switch_mm`.
- Integrates directly with generic MM code paths such as page faults, TLB management, cache maintenance, or early memory bring-up.

## Risks
The main risks are architecture-specific drift and weak test coverage: low-level code here often compiles cleanly even when register assumptions, memory ordering, or ABI details are wrong.

## Test/Build Signals
Useful signals are clean compilation with the surrounding architecture config enabled and runtime exercise of the subsystem paths this file implements.
