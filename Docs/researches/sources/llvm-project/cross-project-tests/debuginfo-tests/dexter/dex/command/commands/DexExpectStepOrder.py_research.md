# Research: sources/llvm-project/cross-project-tests/debuginfo-tests/dexter/dex/command/commands/DexExpectStepOrder.py

## Purpose
This command marks source lines that should be stepped in a specified order.

## Important APIs/Data Structures
`DexExpectStepOrder` stores `sequence`, a list of integer order indices, and optionally `on_line`. `get_line()` returns the explicit line or parser line. `eval(step_info)` returns a synthetic `ValueIR` keyed as `DexExpectStepOrder`, using the current line as expression and the step index as value.

## Control Flow
The constructor requires at least one order number and converts all arguments to integers. Controller helper `update_step_watches` calls `eval()` when the current source location hits this command's line or range, attaching the synthetic watch to the step.

## Dependencies
It imports `CommandBase`, `LocIR`, and `ValueIR`; `LocIR` is not used in the active implementation.

## Integration Points
The command integrates with `ControllerHelpers.update_step_watches`, which treats it as a source-location watch. Later scoring can compare the observed step indices against the expected sequence.

## Risks
Unexpected keyword arguments are not explicitly rejected after `on_line` handling. The command relies on external scoring logic to interpret the generated `ValueIR`.

## Test/Build Signals
Expected signals are synthetic watch entries in collected `StepIR` objects and scoring output that detects misordered or missing marked lines.
