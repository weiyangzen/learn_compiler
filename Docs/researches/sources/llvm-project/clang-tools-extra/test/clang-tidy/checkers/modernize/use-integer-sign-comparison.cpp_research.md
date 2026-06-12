# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/modernize/use-integer-sign-comparison.cpp

## Purpose
This is the standard-library baseline test for `modernize-use-integer-sign-comparison`, replacing risky signed/unsigned comparisons with C++20 comparison helpers.

## Important APIs/Data Structures
The file defines `MAX_MACRO`, `FuncParameters`, template functions, and `AllComparisons` with unsigned/signed scalars, arrays, `char` variants, `bool`, enums, C-style casts, `static_cast`, and macro operands.

## Control Flow
The `RUN` line executes the check in C++20-or-later mode. The check should insert `<utility>` and rewrite supported comparisons to `std::cmp_equal`, `std::cmp_less`, `std::cmp_not_equal`, and related functions.

## Dependencies
It depends on C++20 `<utility>` comparison APIs, Clang type/signedness analysis, and FileCheck validation of diagnostics and fixes.

## Integration Points
The test connects the matcher for binary comparison operators with include insertion and fix-it spelling preservation around casts, arrays, macros, and whitespace.

## Risks
False positives on templates, `bool`, enum, or character comparisons would be noisy. Incorrectly preserving explicit casts or macro operands could change semantics or produce invalid code.

## Test/Build Signals
A pass requires the `<utility>` include, diagnostics only on intended mixed-sign comparisons, and exact rewrites to the appropriate `std::cmp_*` helper.
