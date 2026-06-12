# Research: sources/linux/include/linux/ftrace_regs.h

## Purpose
This header defines the generic register accessor layer used by ftrace callbacks. It supplies a default implementation for architectures where `struct ftrace_regs` wraps `struct pt_regs`, while allowing architectures to override every accessor.

## Important APIs/Data Structures
The default `struct __arch_ftrace_regs` embeds `struct pt_regs`. Default macros expose instruction pointer, arguments, stack pointer, return value, frame pointer, register offset lookup, return override, and return-value update. `ftrace_partial_regs_update()` propagates edits from partial `pt_regs` back into `ftrace_regs` where needed. `FTRACE_REGS_MAX_ARGS` defaults to six.

## Control Flow
Ftrace core and callbacks treat `struct ftrace_regs` as opaque. Accessor macros translate it into architecture register state. On architectures with custom register storage, `HAVE_ARCH_FTRACE_REGS` bypasses the default wrapper and expects architecture code to define equivalent operations.

## Dependencies
This header relies on `struct pt_regs` and generic register helpers such as `instruction_pointer()`, `regs_get_kernel_argument()`, `kernel_stack_pointer()`, `regs_return_value()`, and `override_function_with_return()`.

## Integration Points
It is included by `linux/ftrace.h` and by architecture ftrace implementations. Livepatching, direct return overrides, function argument tracing, and graph tracing all depend on consistent accessor semantics.

## Risks
Incorrect architecture accessors can corrupt traced function state. Partial-register updates must preserve instruction pointer and return-value changes. Callers must not access `struct ftrace_regs` fields directly because layout is intentionally architecture-specific.

## Test/Build Signals
Compile both default and architecture-specific configurations. Runtime signals include ftrace callbacks reading arguments, modifying return values, overriding returns, and graph/perf register collection on each supported architecture.
