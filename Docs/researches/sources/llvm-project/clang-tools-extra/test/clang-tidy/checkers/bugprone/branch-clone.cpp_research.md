# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/branch-clone.cpp

## Purpose
This file is a broad regression test for `bugprone-branch-clone`. It verifies diagnostics for identical `if`/`else` branches, repeated bodies inside `else if` chains, consecutive duplicate `switch` branches, and identical true/false operands in conditional operators.

## Important APIs/Data Structures
The file defines many small functions named `test_basic*`, `test_macro*`, `test_chain*`, switch fixtures, ternary fixtures, templates, and class methods. Macros such as `PASTE_CODE`, `COND_INCR`, `CONCAT`, `SWITCH`, `CASE`, and `SEMICOLON_CASE_COLON` are part of the diagnostic-location surface.

## Control Flow
Coverage proceeds from basic if/else bodies through macro-generated branches, conditional chains, nested constructs, templates, member functions, switch case grouping, abnormal switch layouts, Duff's device, and ternary expressions. Positive cases are paired with near-miss no-warning cases.

## Dependencies
The only external dependency is the lit `%check_clang_tidy` harness with `FileCheck`; the source itself is standalone C++ test code.

## Integration Points
The test integrates with clang-tidy's AST comparison logic, macro source-location reporting, template instantiation handling, and switch-branch segmentation.

## Risks
Small source-location changes can invalidate many `CHECK-MESSAGES` lines. The macro and odd-switch cases are especially sensitive to AST traversal assumptions and crash regressions.

## Test/Build Signals
The `RUN` line invokes `%check_clang_tidy %s bugprone-branch-clone %t -- -- -fno-delayed-template-parsing`. Passing requires all expected warnings and notes to match exactly.
