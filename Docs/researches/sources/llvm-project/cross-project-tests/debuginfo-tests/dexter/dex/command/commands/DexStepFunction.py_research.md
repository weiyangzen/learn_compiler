# Research: sources/llvm-project/cross-project-tests/debuginfo-tests/dexter/dex/command/commands/DexStepFunction.py

## Purpose
`DexStepFunction` asks Dexter to break on a function and step through that function after it is hit.

## Important APIs/Data Structures
The command stores `function` as a string and optional `hit_count`. `get_function()` exposes the target name. `get_subcommands()` returns `None`, and `eval()` raises because the command is controller-directed.

## Control Flow
`ConditionalController` converts this command into a `BreakpointRange.step_function`, sets a function breakpoint, then manages stepping, step-out behavior, and instruction breakpoints based on observed backtraces.

## Dependencies
It depends on `CommandBase`.

## Integration Points
This requires debugger support for function breakpoints and, in nested scenarios, program-counter and instruction-breakpoint support. The file notes that it is only supported for DAP-based debuggers.

## Risks
Function-name matching depends on debugger naming and symbol availability. Missing DAP capabilities cause debugger exceptions. `hit_count` is emulated by the controller rather than necessarily using native debugger hit counts.

## Test/Build Signals
Signals are successful function breakpoint setup, trace steps recorded inside the target function, and clean stepping out when the target call stack is no longer active.
