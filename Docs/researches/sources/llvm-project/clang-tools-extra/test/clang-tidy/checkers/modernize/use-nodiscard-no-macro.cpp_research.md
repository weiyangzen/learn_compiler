# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/modernize/use-nodiscard-no-macro.cpp

## Purpose
This default-spelling test verifies `modernize-use-nodiscard` emits standard `[[nodiscard]]` when no replacement macro is configured.

## Important APIs/Data Structures
Class `Foo` has four positive `bool` const member declarations with simple parameter lists.

## Control Flow
The file runs under C++17-or-later. Each candidate declaration should produce a warning and be rewritten by inserting `[[nodiscard]]` before `bool`.

## Dependencies
It depends on C++17 attribute syntax, clang-tidy harness support, and FileCheck regex escaping for square brackets.

## Integration Points
The test covers the default replacement behavior of the check and serves as a minimal standard-mode sanity check.

## Risks
Regression risks include choosing a non-standard replacement by default, failing in C++17 mode, or placing the attribute incorrectly.

## Test/Build Signals
Passing requires four diagnostics and exact `[[nodiscard]]` fix-its.
