# Research: sources/llvm-project/cross-project-tests/debuginfo-tests/dexter/dex/debugger/DebuggerControllers/ConditionalController.py

## Purpose
This controller runs a debugger using targeted conditional, trailing, function, and instruction breakpoints instead of breaking on every source line. It powers `DexLimitSteps`, `DexContinue`, `DexStepFunction`, and `DexFinishTest` behavior.

## Important APIs/Data Structures
`BreakpointRange` models a leading breakpoint, optional expression/value conditions, source range, hit count, finish behavior, continue behavior, function target, or address target. `ConditionalController` stores breakpoint ranges, watch set, step index, timing options, and a map from leading breakpoint IDs to ranges.

## Control Flow
Initialization builds ranges from parsed commands. `_set_leading_bps()` installs conditional, function, or ordinary leading breakpoints. `_run_debugger_custom()` launches, waits for breakpoints, collects step info, handles hit counts, installs trailing range or instruction breakpoints, manages `DexStepFunction` backtrace stepping, records selected steps, and continues/steps/steps out until finish or timeout.

## Dependencies
It imports `os`, `time`, `defaultdict`, `chain`, controller helpers, `DebuggerControllerBase`, `DebuggerBase`, `DebuggerException`, `Timeout`, and `LocIR`; some imports are not used in active code.

## Integration Points
This controller consumes command objects produced by `ParseCommand` and drives debugger adapters through `DebuggerBase`. It requires debugger support for conditional breakpoints, function breakpoints, instruction breakpoints, stepping, continuing, and `get_pc` for some flows.

## Risks
dbgeng is explicitly unsupported. Function stepping relies on string backtrace comparisons and PC lookup in frame one. Timeout handling breaks loops but may leave partial traces. DAP capability gaps become runtime debugger exceptions.

## Test/Build Signals
Signals are targeted breakpoint creation, collected steps only in requested regions/functions, timeout log messages when stalled, and clean exit when `DexFinishTest` or process termination occurs.
