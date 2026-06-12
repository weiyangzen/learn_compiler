# Research: sources/llvm-project/cross-project-tests/debuginfo-tests/dexter/dex/command/commands/DexFinishTest.py

## Purpose
`DexFinishTest` lets a Dexter test stop collection after a specified line and optional condition have been hit enough times.

## Important APIs/Data Structures
The command stores optional `expression` and `values`, required `on_line`, and optional `hit_count` defaulting to zero. It returns no subcommands and its `eval()` raises because controllers interpret it directly.

## Control Flow
The parser builds the command. `DefaultController` converts it into an `EarlyExitCondition` and checks it at each collected step. `ConditionalController` converts it into a `BreakpointRange.finish_test` and exits when the leading breakpoint is removed.

## Dependencies
It depends only on `CommandBase`.

## Integration Points
This command integrates command parsing with both default and conditional debugger controllers. Conditional forms evaluate comparison expressions in the debugger for consistency with breakpoint conditions.

## Risks
The constructor requires `on_line`; missing it causes a parse-time `TypeError`. Conditional values are stringified, so tests must use debugger-valid expression fragments.

## Test/Build Signals
Runtime signal is an early stop in trace collection after the desired line/condition/hit count. Invalid arity should surface as parser diagnostics.
