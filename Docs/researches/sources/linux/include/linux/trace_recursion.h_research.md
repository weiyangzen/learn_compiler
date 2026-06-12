# Research: sources/linux/include/linux/trace_recursion.h

## Purpose
This header implements per-task tracing recursion guards so ftrace, trace events, and related code can avoid re-entering themselves from nested contexts.

## Important APIs/data structures
- Context bit definitions split recursion state by interrupt/NMI/task context and by tracing subsystem start offsets.
- Macros such as `trace_recursion_set()`, `trace_recursion_clear()`, and `trace_recursion_test()` manipulate `current->trace_recursion`.
- Helpers include `trace_get_context_bit()`, `trace_test_and_set_recursion()`, `trace_clear_recursion()`, `ftrace_test_recursion_trylock()`, and `ftrace_test_recursion_unlock()`.
- Optional hooks record recursion sites and validate RCU watching state depending on Kconfig.

## Control flow
Tracing code computes the current interrupt context bit, adds the subsystem offset, disables preemption for the protected section, sets the recursion bit, and either proceeds or aborts if the bit was already set. On exit it clears the bit and re-enables preemption.

## Dependencies
The header depends on interrupt context helpers, scheduler/current task state, tracing Kconfig, optional recursion recording, and optional RCU validation.

## Integration points
It is used by ftrace callbacks, trace-event emission, trace arrays, and any tracing path that can be triggered by code already inside tracing.

## Risks
Forgetting to clear a bit suppresses later tracing for that task/context. Missing a guard can recurse into tracing and overflow stacks or corrupt buffers. Context bit calculations must stay aligned with interrupt/NMI state semantics.

## Test/build signals
Signals include building with tracing enabled/disabled, recursion-recording configs, and RCU validation configs. Runtime stress should exercise nested tracepoints, interrupts during tracing, and clean recovery after recursion rejection.
