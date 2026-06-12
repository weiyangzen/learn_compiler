# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/macro-repeated-side-effects.c

## Purpose
This C clang-tidy regression test tests `bugprone-macro-repeated-side-effects`, which reports macro arguments with side effects that are evaluated more than once in the expansion. The file is C-mode coverage for the checker, not just a C++ duplicate.

## Important APIs/Data Structures
The important surface is function-like macros, macro parameters, increment/decrement, assignments, nested macros, token reuse counts, and FileCheck notes for repeated expansion sites.  The local fixtures define functions such as `bad`, `question`, `fp1`, `pass`, `large`; macros such as `badA`, `MIN`, `LIMIT`, `UNROLL`, `strchrs`. The comments with `CHECK-MESSAGES`, `CHECK-NOTES`, `CHECK-FIXES`, and related suffixes are part of the test contract because they define exactly which diagnostics, notes, and rewrites the checker must produce.

## Control Flow
The file calls macros with side-effecting arguments and verifies diagnostics for the specific argument positions. Notes mark each use in the macro body that repeats the effect, while negative cases cover safe single-use arguments. For this specific file, `macro-repeated-side-effects.c` contains 125 source lines and is organized as a sequence of small fixtures rather than as one executable program.  Representative expected warning text includes: `side effects in the 1st macro argument `x` are repeated in macro expansion`; `side effects in the 1st macro argument `x``; `side effects in the 2nd macro argument `y``; `side effects in the 1st macro argument `A``.

## Dependencies
 The file is mostly self-contained and uses local declarations or minimal built-in language constructs. The external dependency is the LLVM lit `%check_clang_tidy` helper plus FileCheck-style comments embedded in the source. It is driven by `1` `RUN:` directive(s) using `%check_clang_tidy`.

## Integration Points
The file integrates with the clang-tools-extra test suite through its `RUN:` lines and with the named checker `macro-repeated-side-effects` through expected diagnostics in comments. It also integrates with Clang parsing and semantic analysis for the selected language mode, target flags, and checker configuration, so this test is useful when changing either the checker implementation or the frontend behavior that supplies AST nodes and type information.

## Risks
Nested macro expansion and argument position tracking are easy to get wrong. The checker must not warn on repeated pure arguments, but must still trace side effects through layered macro definitions. In this file, the encoded risk surface is visible in 0 diagnostic-check lines, 38 note-check lines, 0 fix-it-check lines, and 38 negative-check lines. Those counts matter because removing or broadening a matcher can silently change positive and negative coverage in different ways.

## Test/Build Signals
A passing signal is that `%check_clang_tidy` emits exactly the expected diagnostics and fix-it output for `sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/macro-repeated-side-effects.c` under the configured standard, target, and options. A failing signal would be missing warnings, extra warnings on negative cases, changed wording or source locations in `CHECK` comments, or changed fix-it text where `CHECK-FIXES` is present. This report is based only on the listed source file and its embedded test directives.
