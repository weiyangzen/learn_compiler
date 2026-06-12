# Research: sources/linux/arch/openrisc/mm/fault.c

## Purpose
OpenRISC page-fault handler that resolves user and kernel faults, cooperates with perf and VM accounting, and reports fatal cases.

## Important APIs/Data Structures
- functions: `do_page_fault`
- data structures/types: `struct pt_regs`, `struct task_struct`, `struct mm_struct`, `struct vm_area_struct`, `struct exception_table_entry`
- macros/constants: `NUM_TLB_ENTRIES`, `TLB_OFFSET`

## Control Flow
The page-fault path inspects fault context, resolves the relevant VMA, invokes the generic fault handler for recoverable cases, and branches to kernel oops, `SIGBUS`, or `SIGSEGV` handling when recovery is impossible.

## Dependencies
- Direct includes: `linux/mm.h`, `linux/interrupt.h`, `linux/extable.h`, `linux/sched/signal.h`, `linux/perf_event.h`, `linux/uaccess.h`, `asm/bug.h`, `asm/mmu_context.h`

## Integration Points
- Consumed by neighboring architecture code through entry points such as `do_page_fault`.
- Integrates directly with generic MM code paths such as page faults, TLB management, cache maintenance, or early memory bring-up.

## Risks
Fault handlers must distinguish recoverable VM faults from fatal kernel faults while holding the right locks. Small control-flow mistakes can deadlock or mis-signal tasks.

## Test/Build Signals
Useful signals are clean compilation with the surrounding architecture config enabled and runtime exercise of the subsystem paths this file implements. Page-fault stress and kernel exception-fixup tests are the relevant runtime checks.
