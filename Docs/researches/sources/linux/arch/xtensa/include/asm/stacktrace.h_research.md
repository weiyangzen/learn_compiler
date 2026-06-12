# Research: sources/linux/arch/xtensa/include/asm/stacktrace.h

## Purpose
- Declares the Xtensa stack-walking interfaces used by backtrace, perf, and debugging code.

## Important APIs/Data Structures
- `struct stackframe { pc, sp; }`, helper `stack_pointer()`, and walkers `walk_stackframe()`, `xtensa_backtrace_kernel()`, and `xtensa_backtrace_user()`.

## Control Flow
- `stack_pointer()` chooses either the current hardware stack pointer or a saved `task->thread.sp`, letting callers inspect live or blocked tasks.
- The higher-level walkers separate kernel and user unwind behavior and accept callback hooks for each frame.

## Dependencies
- Depends on `linux/sched.h` and the task thread layout from Xtensa process code.

## Integration Points
- Used by the perf PMU callchain support, stack dump code, and any architecture-specific backtrace helpers.

## Risks
- Backtrace quality depends on the invariants of `thread.sp` and the exception-frame layout; bad assumptions produce misleading diagnostics rather than explicit failures.

## Test/Build Signals
- Build signal is successful linkage against stacktrace implementations.
- Runtime signals are sensible kernel and user callchains in perf and debug output.
