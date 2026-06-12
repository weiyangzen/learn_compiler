# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/misplaced-operator-in-strlen-in-alloc.c

## Purpose
This C clang-tidy regression test checks `bugprone-misplaced-operator-in-strlen-in-alloc`, which catches allocation-size expressions where `+ 1` or similar arithmetic is accidentally applied inside a string-length call argument. The file is C-mode coverage for the checker, not just a C++ duplicate.

## Important APIs/Data Structures
The important surface is `strlen`, `strnlen`, `strnlen_s`, wide string length functions, `malloc`/allocation expressions, C and C++ call syntax, and fix-it movement of the operator outside the length-call argument.  The local fixtures define functions such as `strlen`, `strnlen`, `strnlen_s`, `wcslen`, `wcsnlen`. The comments with `CHECK-MESSAGES`, `CHECK-NOTES`, `CHECK-FIXES`, and related suffixes are part of the test contract because they define exactly which diagnostics, notes, and rewrites the checker must produce.

## Control Flow
The tests build allocation calls around length functions with misplaced arithmetic and verify rewrites from `strlen(ptr + n)`-style forms to length result arithmetic. Negative checks cover non-allocation uses and intentionally different expressions. For this specific file, `misplaced-operator-in-strlen-in-alloc.c` contains 85 source lines and is organized as a sequence of small fixtures rather than as one executable program.  Representative expected warning text includes: `addition operator is applied to the argument of strlen`; `addition operator is applied to the argument of strnlen`; `addition operator is applied to the argument of strnlen_s`; `addition operator is applied to the argument of wcslen`.

## Dependencies
 The file is mostly self-contained and uses local declarations or minimal built-in language constructs. The external dependency is the LLVM lit `%check_clang_tidy` helper plus FileCheck-style comments embedded in the source. It is driven by `1` `RUN:` directive(s) using `%check_clang_tidy`.

## Integration Points
The file integrates with the clang-tools-extra test suite through its `RUN:` lines and with the named checker `misplaced-operator-in-strlen-in-alloc` through expected diagnostics in comments. It also integrates with Clang parsing and semantic analysis for the selected language mode, target flags, and checker configuration, so this test is useful when changing either the checker implementation or the frontend behavior that supplies AST nodes and type information.

## Risks
The checker must understand both allocation context and string-length call shape. Fix-its can change semantics if pointer arithmetic was intentional or if the allocation expression has complex nesting. In this file, the encoded risk surface is visible in 13 diagnostic-check lines, 0 note-check lines, 10 fix-it-check lines, and 3 negative-check lines. Those counts matter because removing or broadening a matcher can silently change positive and negative coverage in different ways.

## Test/Build Signals
A passing signal is that `%check_clang_tidy` emits exactly the expected diagnostics and fix-it output for `sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/misplaced-operator-in-strlen-in-alloc.c` under the configured standard, target, and options. A failing signal would be missing warnings, extra warnings on negative cases, changed wording or source locations in `CHECK` comments, or changed fix-it text where `CHECK-FIXES` is present. This report is based only on the listed source file and its embedded test directives.
