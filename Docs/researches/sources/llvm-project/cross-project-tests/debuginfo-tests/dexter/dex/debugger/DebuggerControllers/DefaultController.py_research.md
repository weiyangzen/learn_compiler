# Research: sources/llvm-project/cross-project-tests/debuginfo-tests/dexter/dex/debugger/DebuggerControllers/DefaultController.py

## Purpose
This is Dexter's broad stepping controller. It sets breakpoints on every line of every source file, records debugger state at each stop, and steps through source code while continuing through non-source frames.

## Important APIs/Data Structures
`EarlyExitCondition` stores `on_line`, `hit_count`, `expression`, and `values` for `DexFinishTest`. `DefaultController` stores source files, collected watch requests, and a step index.

## Control Flow
`_break_point_all_lines()` adds a breakpoint for every line in every source file. `_run_debugger_custom()` records debugger identity, launches, gathers command watches, loops up to `max_steps`, waits for the debugger to stop, collects `StepIR`, updates source-location watches, appends steps, checks early exit, then steps in source files or continues elsewhere.

## Dependencies
It imports `chain`, `os`, `time`, `DebuggerControllerBase`, controller helpers, `DebuggerException`, `LoadDebuggerException`, and `Timeout`.

## Integration Points
This controller is imported by `Debuggers.py` and is the default debugger-driving strategy. It consumes every command's `get_watches()` output and emits steps into `step_collection`.

## Risks
Breaking every line can be slow and may stress debuggers on large files. `_break_point_all_lines` wraps breakpoint failures in a questionable `LoadDebuggerException(DebuggerException.msg)` reference. Timeout handling can produce partial traces.

## Test/Build Signals
Signals are line breakpoint setup, recorded `StepIR` entries up to `max_steps`, early finish behavior, and a `DebuggerException` when maximum steps are reached.
