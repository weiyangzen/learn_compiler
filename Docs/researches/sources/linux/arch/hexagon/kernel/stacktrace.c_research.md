# Research: sources/linux/arch/hexagon/kernel/stacktrace.c

## Purpose
This file implements a simple Hexagon stack-trace collector for the generic stacktrace API. It walks saved frame pointers and records program counters into a caller-provided trace buffer.

## Important APIs/Data Structures
The local helper structure is `struct stackframe`, and the exported API is `save_stack_trace(struct stack_trace *trace)`, which is published with `EXPORT_SYMBOL_GPL`. The implementation depends on task stack geometry and thread-info boundaries to validate frame traversal.

## Control Flow
`save_stack_trace()` starts from the current frame, iterates through linked frames while respecting stack bounds, and stores return addresses until the buffer fills or an invalid frame terminates the walk. The algorithm is intentionally linear and conservative because it must work from live kernel context.

## Dependencies
It depends on generic scheduler, task-stack, stacktrace, thread-info, and module headers. The unwinding rules also depend implicitly on the stack-frame conventions established by context-switch and trap code in other Hexagon files.

## Integration Points
The function is built only when `CONFIG_STACKTRACE` enables `stacktrace.o`, and generic kernel debugging facilities can call it through the exported symbol. Its frame-walking expectations should stay aligned with `process.c` and `traps.c`, which also unwind stacks.

## Risks
Frame-pointer-based unwinding fails if compiler or assembly conventions change without corresponding updates here. Invalidation logic that is too loose risks reading arbitrary memory, while logic that is too strict yields truncated traces.

## Test/Build Signals
The build signal is the optional `CONFIG_STACKTRACE` object inclusion. Runtime signals include usable stack traces in debugging paths and the absence of crashes while unwinding damaged or unusual stacks.
