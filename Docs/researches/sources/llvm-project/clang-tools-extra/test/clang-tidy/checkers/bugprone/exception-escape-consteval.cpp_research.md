# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/exception-escape-consteval.cpp

## Purpose
This small C++20 test verifies that `bugprone-exception-escape` handles `consteval` functions without incorrectly warning when the evaluated call path cannot throw.

## Important APIs/Data Structures
Namespace `GH104457` defines `consteval_fn`, which throws only for argument zero, and a `noexcept` function `test` that calls it with argument one.

## Control Flow
The control flow is a constant-evaluated branch. The throwing branch exists but is not selected for the call in `test`.

## Dependencies
It uses `%check_clang_tidy` in C++20-or-later mode with exceptions enabled and `-Wno-everything`.

## Integration Points
It checks interaction between exception-escape analysis and immediate functions/constant evaluation.

## Risks
A path-insensitive treatment of `consteval_fn` could incorrectly report that `test` may throw.

## Test/Build Signals
The `RUN` line invokes `bugprone-exception-escape`; absence of `CHECK-MESSAGES` indicates the file should produce no warnings.
