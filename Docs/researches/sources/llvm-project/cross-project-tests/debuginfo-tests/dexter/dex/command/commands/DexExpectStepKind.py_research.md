# Research: sources/llvm-project/cross-project-tests/debuginfo-tests/dexter/dex/command/commands/DexExpectStepKind.py

## Purpose
This command records an expected count for a particular Dexter step kind.

## Important APIs/Data Structures
`DexExpectStepKind` accepts two arguments: a step kind name and a count. It validates the kind against `StepKind.__members__`, then stores the enum value in `self.name` and the expected count in `self.count`.

## Control Flow
The parser constructs the object and validates arguments immediately. `eval()` is a placeholder because the actual evaluation is mixed into heuristic logic elsewhere, as noted by the source comment.

## Dependencies
It depends on `CommandBase` and `dex.dextIR.StepIR.StepKind`.

## Integration Points
The command is included in `_get_valid_commands()` and participates in parser output. It integrates with scoring or heuristic code outside this file that reads the `name` and `count` attributes.

## Risks
The split evaluation location is fragile: changing fields here can silently break heuristic code. The count is not type-checked in this constructor.

## Test/Build Signals
Parser tests or command tests should reject unknown step-kind strings. End-to-end signal is a Dexter report that accounts for expected step-kind counts.
