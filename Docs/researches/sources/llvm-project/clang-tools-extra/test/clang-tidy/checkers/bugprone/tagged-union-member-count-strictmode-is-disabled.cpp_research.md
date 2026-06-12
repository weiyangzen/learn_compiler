# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/tagged-union-member-count-strictmode-is-disabled.cpp

## Purpose
This fixture verifies `bugprone-tagged-union-member-count` with strict mode disabled.

## Important APIs/Data Structures
The file defines `Incorrect`, with one tag and two union members, and `CorrectBecauseStrictModeIsDisabled`, with three tags and two union members.

## Control Flow
There is no runtime logic. With strict mode disabled, only "more data members than tags" is reported; the fewer-data-members case is intentionally accepted.

## Dependencies
The RUN line configures strict mode as disabled for the checker.

## Integration Points
It validates candidate selection and warning thresholds under less aggressive mode.

## Risks
Non-strict mode should avoid ambiguous cases; otherwise the checker can be noisy in complex records with multiple enums or unions.

## Test/Build Signals
Passing means only non-strict eligible tagged unions produce warnings.
