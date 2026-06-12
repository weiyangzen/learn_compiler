# Research: sources/linux/include/linux/stacktrace.h

## Purpose
This header declares generic and architecture stack-trace collection, printing, and reliable-walk interfaces.

## Important APIs/Data Structures
Important types are `stack_trace_consume_fn` and, on non-`CONFIG_ARCH_STACKWALK` builds, `struct stack_trace`. APIs include `arch_stack_walk()`, `arch_stack_walk_reliable()`, `arch_stack_walk_user()`, `stack_trace_print()`, `stack_trace_snprint()`, `stack_trace_save*()`, `filter_irq_stacks()`, and `stack_trace_save_tsk_reliable()`.

## Control Flow
When architecture stack walking is enabled, arch code invokes a consumer callback for each frame. Generic stacktrace APIs save, print, or format collected entries when `CONFIG_STACKTRACE` is enabled. Reliable task stack traces return `-ENOSYS` unless both stacktrace and reliable-stacktrace support are configured.

## Dependencies
It depends on `task_struct`, `pt_regs`, architecture errno values, and stack walking support selected by kernel configuration.

## Integration Points
Debugging, tracing, livepatch reliability checks, sanitizers, and stack depot users depend on these declarations to collect call stacks.

## Risks
Risks include treating unreliable traces as reliable, walking another task without pinning/inactivity guarantees, stack-size truncation, and using unavailable APIs under configs that compile to stubs.

## Test/Build Signals
Signals include builds with `CONFIG_STACKTRACE`, `CONFIG_ARCH_STACKWALK`, and `CONFIG_HAVE_RELIABLE_STACKTRACE`, plus runtime stack dump tests, user-stack collection tests, IRQ-stack filtering, and livepatch reliable-stack validation.
