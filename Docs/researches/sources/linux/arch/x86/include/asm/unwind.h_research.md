# Research: sources/linux/arch/x86/include/asm/unwind.h

## Purpose
Defines the x86 kernel stack-unwinding state object and the core public API used by stack traces, oops reporting, livepatch-like introspection, and any code that must walk kernel frames across ORC, frame-pointer, or minimal unwinders.

## Important APIs/Data Structures
`struct unwind_state` is the central data structure, containing `stack_info`, task context, graph/rethook tracking, error state, and configuration-specific frame state for ORC, frame-pointer, or simple unwinding. Public APIs are `__unwind_start()`, `unwind_start()`, `unwind_next_frame()`, `unwind_get_return_address()`, `unwind_get_return_address_ptr()`, `unwind_done()`, `unwind_error()`, `unwind_get_entry_regs()`, `unwind_init()`, and `unwind_module_init()`, plus helper recovery functions `unwind_recover_rethook()` and `unwind_recover_ret_addr()`.

## Control Flow
Callers initialize an `unwind_state` with `unwind_start()`, which defaults `first_frame` from `get_stack_pointer(task, regs)`, then repeatedly call `unwind_next_frame()` until `unwind_done()` or `unwind_error()` becomes true. During each step, return addresses may be repaired through ftrace graph and rethook recovery helpers so the walker sees logical call edges rather than tracing trampolines.

## Dependencies
The header depends on scheduler types, ftrace, rethook, ptrace, and stacktrace support. Behavior is strongly conditioned by `CONFIG_UNWINDER_ORC`, `CONFIG_UNWINDER_FRAME_POINTER`, `CONFIG_RETHOOK`, and `CONFIG_SMP`.

## Integration Points
It is the main architecture interface for kernel backtracing. Oops paths, stack dump helpers, objtool/ORC metadata initialization, ftrace graph tracing, and rethook instrumentation all integrate through this API.

## Risks
Unwinding is correctness-critical for debugging and for any subsystem that relies on call-chain fidelity. The need to recover addresses modified by ftrace and rethook, plus the special `READ_ONCE_TASK_STACK()` handling for remote tasks, shows how easy it is for naive stack reads to report bogus frames or trigger KASAN false positives.

## Test/Build Signals
Build signals include which unwinder backend is configured and whether module ORC metadata support is compiled. Runtime validation comes from reliable stack traces across interrupts, entry frames, ftrace/rethook instrumentation, and remote-task unwinds without spurious errors.
