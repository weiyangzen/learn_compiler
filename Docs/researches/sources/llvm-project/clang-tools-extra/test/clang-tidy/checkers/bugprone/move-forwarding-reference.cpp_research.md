# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/move-forwarding-reference.cpp

## Purpose
This C++ clang-tidy regression test covers `bugprone-move-forwarding-reference`, which warns when a forwarding reference is passed to `std::move` instead of `std::forward`. 

## Important APIs/Data Structures
The important surface is template type parameters, forwarding references, `std::move`, `std::forward`, type aliases, lambdas/templates, and fix-it replacement preserving template argument spelling.  The local fixtures define types such as `template`, `SomeClass`, `A`; functions such as `f1`, `SomeT`, `f2`, `f3`, `f4`; macros such as `MOVE`. The comments with `CHECK-MESSAGES`, `CHECK-NOTES`, `CHECK-FIXES`, and related suffixes are part of the test contract because they define exactly which diagnostics, notes, and rewrites the checker must produce.

## Control Flow
The file creates templated functions and methods with forwarding references, then moves those references in ways that should be forwarded. Fix checks verify replacement with `std::forward<T>(param)` while negative cases cover non-forwarding references. For this specific file, `move-forwarding-reference.cpp` contains 135 source lines and is organized as a sequence of small fixtures rather than as one executable program.  Representative expected warning text includes: `forwarding reference passed to`.

## Dependencies
 Direct includes visible in this file: `#include <utility>`. The external dependency is the LLVM lit `%check_clang_tidy` helper plus FileCheck-style comments embedded in the source. It is driven by `1` `RUN:` directive(s) using `%check_clang_tidy`. Standards exercised: `c++14-or-later`.

## Integration Points
The file integrates with the clang-tools-extra test suite through its `RUN:` lines and with the named checker `move-forwarding-reference` through expected diagnostics in comments. It also integrates with Clang parsing and semantic analysis for the selected language mode, target flags, and checker configuration, so this test is useful when changing either the checker implementation or the frontend behavior that supplies AST nodes and type information.

## Risks
Forwarding-reference detection depends on template deduction context. Fix-its must choose the correct template parameter and avoid changing ordinary rvalue references or intentional moves. In this file, the encoded risk surface is visible in 10 diagnostic-check lines, 0 note-check lines, 7 fix-it-check lines, and 0 negative-check lines. Those counts matter because removing or broadening a matcher can silently change positive and negative coverage in different ways.

## Test/Build Signals
A passing signal is that `%check_clang_tidy` emits exactly the expected diagnostics and fix-it output for `sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/move-forwarding-reference.cpp` under the configured standard, target, and options. A failing signal would be missing warnings, extra warnings on negative cases, changed wording or source locations in `CHECK` comments, or changed fix-it text where `CHECK-FIXES` is present. This report is based only on the listed source file and its embedded test directives.
