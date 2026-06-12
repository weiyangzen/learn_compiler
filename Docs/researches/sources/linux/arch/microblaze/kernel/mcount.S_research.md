# Research: sources/linux/arch/microblaze/kernel/mcount.S

## Purpose
Provides the assembly trampolines for function tracing and function-graph tracing on MicroBlaze.

## Important APIs/Data Structures
Defines `_mcount`, `ftrace_stub`, `ftrace_caller`, `ftrace_call_graph`, `ftrace_call`, and `return_to_handler`. The file also defines `SAVE_REGS` and `RESTORE_REGS` macros for preserving execution state around tracing callbacks.

## Control Flow
`_mcount` optionally begins with a dynamic-ftrace barrier return, otherwise saves registers and the caller return address. In graph-tracing builds it optionally calls `prepare_ftrace_return()` and may skip normal tracing if graph handling consumed the event. In normal tracing it loads either the static or dynamically patched trace target, then branches to it with the current and parent call addresses. `return_to_handler` is the graph-trace return trampoline: it calls `ftrace_return_to_handler()`, restores registers, and returns to the replacement address.

## Dependencies
Depends on the C ftrace helpers in `ftrace.c` and generic ftrace symbols patched or tested at runtime.

## Integration Points
`ftrace.c` rewrites instructions in `ftrace_call`, `ftrace_call_graph`, and the dynamic-ftrace barrier in `ftrace_caller`.

## Risks
Tracing correctness depends on exact register-save layout and the patched instruction stream. The file explicitly notes uncertainty about saving more registers than needed.

## Test/Build Signals
Build gating is via tracing config symbols. Runtime signals are whether function tracing can patch in/out callsites and graph returns without corrupting execution.
