# Research: sources/llvm-project/cross-project-tests/debuginfo-tests/dexter/dex/command/commands/DexUnreachable.py

## Purpose
`DexUnreachable` marks a line or range that should never be stepped on during the debugger trace.

## Important APIs/Data Structures
The command accepts no positional arguments. It can store `_from_line` and `_to_line` through `on_line` or paired `from_line`/`to_line`. `eval(step_info)` returns a synthetic `ValueIR` indicating that unreachable code was reached.

## Control Flow
`ControllerHelpers.update_step_watches` checks current source location against `DexUnreachable` commands. If a matching line is hit, it calls `eval()` and attaches the resulting watch to the step, allowing later scoring to flag failure.

## Dependencies
It imports `CommandBase` and `ValueIR`.

## Integration Points
This command integrates with controllers as a source-location watch rather than a debugger expression watch. It contributes failure evidence through `StepIR.watches`.

## Risks
Supplying only one side of `from_line`/`to_line` raises a type error. Correct behavior depends on source path matching in `update_step_watches`.

## Test/Build Signals
A passing test should never produce the synthetic `DexUnreachable` watch. If the marked line is stepped, the trace includes a watch with expression `Unreachable`.
