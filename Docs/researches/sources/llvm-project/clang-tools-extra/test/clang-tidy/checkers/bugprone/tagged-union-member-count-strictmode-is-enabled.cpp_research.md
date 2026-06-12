# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/tagged-union-member-count-strictmode-is-enabled.cpp

## Purpose
This fixture verifies `bugprone-tagged-union-member-count` with strict mode enabled.

## Important APIs/Data Structures
It contains `IncorrectBecauseStrictmodeIsEnabled`, with three tags and two union members, and `Correct`, with matching three tags and three union members.

## Control Flow
The test is declaration based. Strict mode enables reporting of "fewer data members than tags"; the matching-count record is a no-warning control.

## Dependencies
The RUN line enables strict mode for the checker.

## Integration Points
It validates strict-mode option behavior, ambiguous candidate treatment, and diagnostic source placement on record declarations.

## Risks
Strict mode increases false-positive risk for records that merely contain an enum and union without semantic tag/data coupling.

## Test/Build Signals
Passing means strict-mode diagnostics match FileCheck expectations and differ from the disabled-mode fixture where intended.
