# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/modernize/use-equals-default-cxx20.cpp

## Purpose
This C++20-specific test verifies that `modernize-use-equals-default` still diagnoses trivial default constructors and destructors under C++20 rules.

## Important APIs/Data Structures
`Priv` contains private in-class default constructor and destructor bodies. `PrivOutOfLine` provides an out-of-line constructor body.

## Control Flow
The file is run with `%check_clang_tidy -std=c++20`. The check should emit three diagnostics and rewrite each trivial body to `= default`.

## Dependencies
It depends on the clang-tidy harness and Clang's C++20 parser. The test has no header dependencies.

## Integration Points
It integrates with the `modernize-use-equals-default` special-member matcher and fix-it logic for C++20 private members and external definitions.

## Risks
C++20 changes around special member generation can make defaulting decisions sensitive. This test guards against losing valid diagnostics or generating invalid private-member fixes.

## Test/Build Signals
The expected signals are three `CHECK-MESSAGES` entries and fixes for `Priv()`, `~Priv()`, and `PrivOutOfLine::PrivOutOfLine()`.
