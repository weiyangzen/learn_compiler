# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/float-loop-counter.c

## Purpose
This C clang-tidy regression test checks that `bugprone-float-loop-counter` diagnoses floating-point loop induction variables. The file is C-mode coverage for the checker, not just a C++ duplicate.

## Important APIs/Data Structures
The important surface is `for` loop initializers, conditions, increments, and floating scalar variables used as counters.  The local fixtures define functions such as `g`, `c`, `match`, `not_match`. The comments with `CHECK-MESSAGES`, `CHECK-NOTES`, `CHECK-FIXES`, and related suffixes are part of the test contract because they define exactly which diagnostics, notes, and rewrites the checker must produce.

## Control Flow
The file drives simple loops with floating and non-floating counters so the checker can distinguish a problematic induction expression from acceptable integer loop control. For this specific file, `float-loop-counter.c` contains 28 source lines and is organized as a sequence of small fixtures rather than as one executable program.  Representative expected warning text includes: `loop induction expression should not have floating-point type`.

## Dependencies
 The file is mostly self-contained and uses local declarations or minimal built-in language constructs. The external dependency is the LLVM lit `%check_clang_tidy` helper plus FileCheck-style comments embedded in the source. It is driven by `1` `RUN:` directive(s) using `%check_clang_tidy`.

## Integration Points
The file integrates with the clang-tools-extra test suite through its `RUN:` lines and with the named checker `float-loop-counter` through expected diagnostics in comments. It also integrates with Clang parsing and semantic analysis for the selected language mode, target flags, and checker configuration, so this test is useful when changing either the checker implementation or the frontend behavior that supplies AST nodes and type information.

## Risks
The main risk is overmatching ordinary floating expressions that are not induction counters, or missing counters when the increment expression is written in a non-canonical form. In this file, the encoded risk surface is visible in 5 diagnostic-check lines, 1 note-check lines, 0 fix-it-check lines, and 0 negative-check lines. Those counts matter because removing or broadening a matcher can silently change positive and negative coverage in different ways.

## Test/Build Signals
A passing signal is that `%check_clang_tidy` emits exactly the expected diagnostics and fix-it output for `sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/float-loop-counter.c` under the configured standard, target, and options. A failing signal would be missing warnings, extra warnings on negative cases, changed wording or source locations in `CHECK` comments, or changed fix-it text where `CHECK-FIXES` is present. This report is based only on the listed source file and its embedded test directives.
