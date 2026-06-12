# Research: sources/linux/arch/sparc/include/asm/processor_64.h

## Purpose
The SPARC64 task/thread architecture state definition, including address-space sizing, FPU state, and trap-time helpers.

## Important APIs/Data Structures
- Key macros/constants: `VA_BITS`, `VPTE_SIZE`, `VPTE_SIZE`, `TASK_SIZE_OF`, `TASK_SIZE`, `STACK_TOP32`, `STACK_TOP64`, `STACK_TOP`, and 13 more.
- Exported or inline entry points: `set_thread_wstate`, `kfree`, `fprs_write`, `__get_wchan`, `do_mathemu`.
- Important data structures/types: `thread_struct`, `task_struct`, `reg_window`, `pt_regs`, `reg_window32`, `fpustate`.

## Control Flow
Most control flow is indirect. Other SPARC MM, trap, scheduler, or driver code includes this header to obtain constants, inlines, or extern declarations, and the actual runtime sequence is shaped by whichever subsystem consumes those definitions.

## Dependencies
- Direct includes: `<asm/asi.h>`, `<asm/pstate.h>`, `<asm/ptrace.h>`, `<asm/page.h>`, `<linux/types.h>`, `<asm/fpumacro.h>`.
- Most dependencies are architectural: consumers need matching SPARC configuration, register semantics, and subsystem expectations.

## Integration Points
Its integration points are the subsystems named by its includes and externs: other SPARC architecture code includes this header to share one low-level contract instead of duplicating register layouts or helper prototypes.

## Risks
- Most symbols here are low-level ABI or MM contracts, so even small field or bit changes can silently break assembly code or generic helpers that assume exact layouts.
- The header is macro-heavy, which increases the chance of type surprises, double evaluation, or include-order coupling if callers are not disciplined.
- Inline assembly and register constraints are a major portability/build risk; small syntax or register-name changes can break the header immediately.
- There is explicit 32-bit versus 64-bit split behavior here, so parity bugs across the two variants are a realistic maintenance risk.

## Test/Build Signals
This is a SPARC64 header with include guards and mostly compile-time surface area, so the first build signal is successful inclusion in the architecture objects that consume it.
