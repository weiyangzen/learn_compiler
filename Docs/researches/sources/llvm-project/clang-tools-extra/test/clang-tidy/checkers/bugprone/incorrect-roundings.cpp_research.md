# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/incorrect-roundings.cpp

## Purpose
This C++ clang-tidy regression test tests `bugprone-incorrect-roundings`, which reports the common `(floating + 0.5)` cast-to-integer rounding idiom. 

## Important APIs/Data Structures
The important surface is C-style casts, functional casts, `static_cast`, integer destination types, float/double expressions, unary parentheses, and alternative non-warning arithmetic forms.  The local fixtures define functions such as `b`, `f1`. The comments with `CHECK-MESSAGES`, `CHECK-NOTES`, `CHECK-FIXES`, and related suffixes are part of the test contract because they define exactly which diagnostics, notes, and rewrites the checker must produce.

## Control Flow
The file repeats the rounding idiom through many cast syntaxes and destination integer types, then leaves other arithmetic patterns as negative coverage. Warnings recommend `lround` for the canonical double case. For this specific file, `incorrect-roundings.cpp` contains 138 source lines and is organized as a sequence of small fixtures rather than as one executable program.  Representative expected warning text includes: `casting (double + 0.5) to integer leads to incorrect rounding; consider using lround (#include <cmath>) instead`; `casting (double + 0.5)`.

## Dependencies
 The file is mostly self-contained and uses local declarations or minimal built-in language constructs. The external dependency is the LLVM lit `%check_clang_tidy` helper plus FileCheck-style comments embedded in the source. It is driven by `1` `RUN:` directive(s) using `%check_clang_tidy`.

## Integration Points
The file integrates with the clang-tools-extra test suite through its `RUN:` lines and with the named checker `incorrect-roundings` through expected diagnostics in comments. It also integrates with Clang parsing and semantic analysis for the selected language mode, target flags, and checker configuration, so this test is useful when changing either the checker implementation or the frontend behavior that supplies AST nodes and type information.

## Risks
The checker must recognize semantically equivalent syntax while avoiding arbitrary casts that happen to contain `0.5`. It is particularly sensitive to parenthesized expressions and destination type detection. In this file, the encoded risk surface is visible in 51 diagnostic-check lines, 0 note-check lines, 0 fix-it-check lines, and 0 negative-check lines. Those counts matter because removing or broadening a matcher can silently change positive and negative coverage in different ways.

## Test/Build Signals
A passing signal is that `%check_clang_tidy` emits exactly the expected diagnostics and fix-it output for `sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/incorrect-roundings.cpp` under the configured standard, target, and options. A failing signal would be missing warnings, extra warnings on negative cases, changed wording or source locations in `CHECK` comments, or changed fix-it text where `CHECK-FIXES` is present. This report is based only on the listed source file and its embedded test directives.
