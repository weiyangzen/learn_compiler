# Research: sources/linux/arch/microblaze/kernel/unwind.c

## Purpose
Implements heuristic stack unwinding for MicroBlaze without frame pointers.

## Important APIs/Data Structures
Key helpers are `get_frame_size()`, `find_frame_creation()`, `lookup_prev_stack_frame()`, `microblaze_unwind_inner()`, and public `microblaze_unwind()`. It also consumes `microblaze_trap_handlers` from `entry.S`.

## Control Flow
The unwinder searches backward through kernel text for an `addik r1, r1, -FRAME_SIZE` prologue, extracts frame size from the instruction encoding, and uses the current frame pointer plus saved return word to step to the caller. If no prologue is found, it treats the function as a leaf and uses the saved `r15` return value. `microblaze_unwind_inner()` records or prints PCs until it reaches user space, invalid state, a trap handler, or a hardware exception handler region. `microblaze_unwind()` chooses a starting PC/SP from either the current task’s `pt_regs`, another task’s saved `cpu_context`, or inline assembly sampling of the current frame.

## Dependencies
Depends on kernel text-range helpers, task stack layout, `struct cpu_context`, exception metadata, and the special `_switch_to` behavior.

## Integration Points
Used by `stacktrace.c`, `traps.c`, and any diagnostic path that requests a MicroBlaze backtrace.

## Risks
This is heuristic unwinding based on instruction-pattern recognition and a bounded backward search. The file explicitly notes that trap unwinding is not implemented, and special-cases hardware exception handlers instead.

## Test/Build Signals
Runtime signals are usable backtraces and debug logs when frame discovery fails. `CONFIG_STACKTRACE` controls collection into trace arrays.
