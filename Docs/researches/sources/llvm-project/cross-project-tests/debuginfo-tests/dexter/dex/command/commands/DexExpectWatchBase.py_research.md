# Research: sources/llvm-project/cross-project-tests/debuginfo-tests/dexter/dex/command/commands/DexExpectWatchBase.py

## Purpose
This file implements the shared logic for watch expectation commands that check debugger-reported values or types across source-line ranges.

## Important APIs/Data Structures
`AddressExpression` represents a named address plus offset. `format_address` and `resolved_value` support address formatting. `DexExpectWatchBase` stores `expression`, expected `values`, line range, order and float-comparison settings, counters, and categorized `StepValueInfo` lists for invalid, irretrievable, optimized-out, expected, unexpected, observed, and misordered watches.

## Control Flow
Constructors validate argument count, line range options, optional `float_range`, and unexpected keywords. `get_watches()` emits one `StepExpectInfo` for frame zero over the line range. `eval(step_collection)` scans collected steps, filters by path and line, retrieves the expression from frame zero, extracts a field through `_get_expected_field`, and handles the result. If ordering is required, it diffs value changes against expected values.

## Dependencies
It depends on `abc`, `difflib`, `math`, `PurePath`, `CommandBase`, `StepExpectInfo`, `StepValueInfo`, and `NonFloatValueInCommand`. `os` and `namedtuple` are imported but not used in active logic.

## Integration Points
`DexExpectWatchValue` and `DexExpectWatchType` inherit this class. `ParseCommand` imports `AddressExpression` so tests can call `address(...)`. Debugger adapters must populate `ProgramState.frames[0].watches` with `ValueIR` objects for requested expressions.

## Risks
Only frame zero is considered. `float_range` validation attempts to convert all expected values and is incompatible with unresolved address expressions. Path comparison uses `PurePath` equality, so normalization differences matter.

## Test/Build Signals
End-to-end signals are populated missing, encountered, unexpected, invalid, optimized-out, and misordered watch lists after command evaluation. Address tests should show formatted address resolution.
