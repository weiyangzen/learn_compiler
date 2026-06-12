# Research: sources/llvm-project/cross-project-tests/debuginfo-tests/dexter/dex/command/commands/DexContinue.py

## Purpose
`DexContinue` tells Dexter's conditional controller to continue execution from one breakpoint to another instead of single-stepping every line in between.

## Important APIs/Data Structures
The command accepts either no positional condition or at least an expression plus expected values. It requires `from_line` and optionally accepts `to_line` and `hit_count`. Stored fields are `expression`, `values`, `from_line`, `to_line`, and `hit_count`.

## Control Flow
The parser builds this object but `eval()` raises because the command is a stepping directive. `ConditionalController._build_bp_ranges` converts it into a `BreakpointRange.continue_from_to`. When the leading breakpoint is hit, the controller may set a trailing breakpoint and call `debugger.go()`.

## Dependencies
It depends only on `CommandBase`.

## Integration Points
This command is only meaningful with `ConditionalController`, and the file notes support only for DAP-based debuggers. It interacts with conditional breakpoints, hit-count emulation, and trailing range breakpoints.

## Risks
Supplying exactly one positional argument is invalid because an expression without values cannot define a condition. Non-DAP debuggers or dbgeng will reject conditional-controller behavior. Incorrect line references can cause the run to miss the intended transition.

## Test/Build Signals
Signals include parser acceptance of valid `from_line` commands, conditional-controller breakpoint setup, and trace output skipping the continued region until the target line is hit.
