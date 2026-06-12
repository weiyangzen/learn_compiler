# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/incorrect-enable-if.cpp

## Purpose
This C++ clang-tidy regression test checks `bugprone-incorrect-enable-if`, which identifies incorrect `std::enable_if` usage that omits `::type`/`typename` in template declarations. 

## Important APIs/Data Structures
The important surface is template parameter lists, `std::enable_if`, alias-like patterns, C++ standard differences through C++20, and fix-it insertion of `typename` and `::type`.  The local fixtures define types such as `ValidClass1`, `InvalidClass`; functions such as `valid_function1`, `valid_function2`, `invalid`, `invalid_extra_whitespace`, `invalid_extra_no_whitespace`. The comments with `CHECK-MESSAGES`, `CHECK-NOTES`, `CHECK-FIXES`, and related suffixes are part of the test contract because they define exactly which diagnostics, notes, and rewrites the checker must produce.

## Control Flow
The test presents malformed enable-if patterns in function templates and class templates, then checks warnings and fix-it output. A separate C++20 run ensures newer parsing does not change legacy diagnostics. For this specific file, `incorrect-enable-if.cpp` contains 55 source lines and is organized as a sequence of small fixtures rather than as one executable program.  Representative expected warning text includes: `incorrect std::enable_if usage detected; use `typename std::enable_if<...>::type``.

## Dependencies
 Direct includes visible in this file: `#include <utility>`. The external dependency is the LLVM lit `%check_clang_tidy` helper plus FileCheck-style comments embedded in the source. It is driven by `2` `RUN:` directive(s) using `%check_clang_tidy`. Standards exercised: `c++11,c++14,c++17`, `c++20-or-later`. Check suffixes: `CXX20`.

## Integration Points
The file integrates with the clang-tools-extra test suite through its `RUN:` lines and with the named checker `incorrect-enable-if` through expected diagnostics in comments. It also integrates with Clang parsing and semantic analysis for the selected language mode, target flags, and checker configuration, so this test is useful when changing either the checker implementation or the frontend behavior that supplies AST nodes and type information.

## Risks
The checker can be confused by dependent template syntax, C++20 rules, and already-correct enable-if aliases. Fix-its must not produce invalid template parameter declarations. In this file, the encoded risk surface is visible in 8 diagnostic-check lines, 0 note-check lines, 13 fix-it-check lines, and 0 negative-check lines. Those counts matter because removing or broadening a matcher can silently change positive and negative coverage in different ways.

## Test/Build Signals
A passing signal is that `%check_clang_tidy` emits exactly the expected diagnostics and fix-it output for `sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/incorrect-enable-if.cpp` under the configured standard, target, and options. A failing signal would be missing warnings, extra warnings on negative cases, changed wording or source locations in `CHECK` comments, or changed fix-it text where `CHECK-FIXES` is present. This report is based only on the listed source file and its embedded test directives.
