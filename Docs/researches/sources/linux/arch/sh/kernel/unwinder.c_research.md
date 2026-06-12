# Research: sources/linux/arch/sh/kernel/unwinder.c

## Purpose
- Provides SH stack unwinder selection and fallback logic, choosing among registered unwinders and recovering when one faults while dumping a stack.

## Important APIs/Data Structures
- Important APIs are the unwinder list, `unwind_stack()`, and the global `unwinder_faulted` flag exported for trap/BUG cooperation.
- Locally defined functions include select_unwinder, unwinder_enqueue, list_for_each, unwinder_register, unwind_stack, BUG.

## Control Flow
- `unwind_stack()` tries the current preferred unwinder, detects whether it faulted, optionally rotates to a simpler fallback unwinder, resets state, and returns the chosen dump result.

## Dependencies
- Includes architecture and kernel interfaces: linux/errno.h, linux/list.h, linux/spinlock.h, linux/module.h, asm/unwinder.h, linux/atomic.h.
- Depends on the local unwinder registration list and trap code that marks `unwinder_faulted` during BUG paths.

## Integration Points
- Exports symbols for other SH or generic kernel code: EXPORT_SYMBOL_GPL(unwind_stack);.
- Integrated into dump-stack, BUG, and diagnostic reporting paths that need architecture-specific call-chain decoding.

## Risks
- Because it intentionally runs during fault processing, recursion and partial-state recovery are the main hazards.

## Test/Build Signals
- File size is 165 lines, which is a rough signal of maintenance complexity and review surface.
- The export of `unwind_stack` is the main integration signal; meaningful runtime testing needs multiple unwinders and induced unwinder faults.
