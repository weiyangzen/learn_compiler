# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/suspicious-memset-usage.c

## Purpose
This negative C fixture verifies that `bugprone-suspicious-memset-usage` does not hide clang diagnostics when `memset` has conflicting declarations.

## Important APIs/Data Structures
The file declares a normal `memset(void *, int, __SIZE_TYPE__)` and then an invalid one-argument overload-style declaration in C, followed by a small `test` function.

## Control Flow
There is minimal runtime flow. The key event is parsing the conflicting declaration and expecting a clang error.

## Dependencies
The RUN line uses `%check_clang_tidy -expect-clang-tidy-error`, so the expected build signal is an error rather than a clean tidy run.

## Integration Points
It integrates the checker with clang diagnostic forwarding and verifies robustness when the target function declarations are invalid.

## Risks
If the checker assumes a valid three-argument `memset`, it could crash or suppress the front-end error. The fixture protects that failure mode.

## Test/Build Signals
Passing means FileCheck sees the conflicting-types error for `memset` while clang-tidy handles the invalid input gracefully.
