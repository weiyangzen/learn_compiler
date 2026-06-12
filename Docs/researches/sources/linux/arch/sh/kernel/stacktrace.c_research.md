# Research: sources/linux/arch/sh/kernel/stacktrace.c

## Purpose
Implements generic stacktrace capture helpers for current or target SH tasks.

## Important APIs/Data Structures
- Key functions: `save_stack_address()`, `save_stack_trace()`, `save_stack_address_nosched()`, `save_stack_trace_tsk()`
- Exported symbols: `save_stack_trace`, `save_stack_trace_tsk`

## Control Flow
save_stack_trace() and save_stack_trace_tsk() construct a trace buffer and invoke unwind_stack() with callbacks that store each visited PC, optionally skipping scheduler frames.

## Dependencies
- Included headers indicate dependencies on `linux/sched.h`, `linux/sched/debug.h`, `linux/stacktrace.h`, `linux/thread_info.h`, `linux/module.h`, `asm/unwinder.h`, `asm/ptrace.h`, `asm/stacktrace.h`.

## Integration Points
Provides the architecture backend for generic stacktrace APIs and relies on the active SH unwinder implementation.

## Risks
If the unwinder or callback contract changes, captured traces become truncated or misleading for all stacktrace users.

## Test/Build Signals
- Build signals are the two GPL exports. Runtime signals are sane trace buffers produced by stacktrace consumers such as debugging, lockdep-style diagnostics, or profiling helpers.
- The file also exposes exported symbols that should appear in the built kernel/module symbol table.
