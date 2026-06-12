# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/sizeof-expression-disable-options.cpp

## Purpose
This C++ test verifies that selected `bugprone-sizeof-expression` subchecks can be disabled by configuration.

## Important APIs and Data Structures
The relevant disabled options are `WarnOnSizeOfConstant`, `WarnOnSizeOfThis`, `WarnOnSizeOfCompareToConstant`, and `WarnOnSizeOfInLoopTermination`. The file still contains a comma-expression `sizeof(A, 1)`.

## Control Flow
Expressions that would normally warn under the disabled options are present but expected to remain silent. The comma-expression warning remains enabled and should still diagnose.

## Dependencies
It depends on clang-tidy option parsing for the sizeof-expression checker.

## Integration Points
It integrates per-subcheck configuration with diagnostic emission.

## Risks
Risks include options accidentally disabling unrelated diagnostics or being ignored after refactors.

## Test/Build Signals
Signals are no warnings for constants, `this`, comparisons, or loop termination, and one warning for `sizeof(..., ...)`.
