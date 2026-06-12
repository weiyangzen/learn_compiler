# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/readability/magic-numbers-ignore-all-float.cpp

## Purpose
Verifies `readability-magic-numbers.IgnoreAllFloatingPointValues` suppresses floating-point diagnostics while integer diagnostics remain active.

## Important APIs/Data Structures
Uses simple variable initializers containing integer and floating-point literals. The check option is supplied in YAML-like `-config` syntax.

## Control Flow
The lit run enables ignoring all floating-point values. Float literals should not produce diagnostics, but integer literal `5` should still warn.

## Dependencies
Depends on `%check_clang_tidy`, the magic-numbers check, and option parsing for `IgnoreAllFloatingPointValues`.

## Integration Points
Validates option plumbing between clang-tidy configuration and the readability check's literal classification logic.

## Risks
A broad ignore option could accidentally suppress integers or fail for float spelling variants. This test guards the option boundary.

## Test/Build Signals
Passing requires the `IGNFP` suffix warning for integer `5` and absence of float warnings.
