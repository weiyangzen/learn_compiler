# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/readability/function-size.cpp

## Purpose
This main test validates `readability-function-size`, which reports functions exceeding configured thresholds for lines, statements, branches, parameters, nesting, and variables.

## Important APIs/Data Structures
Fixtures include simple functions, templates, lambdas, local classes, macros, branches, loops, nested blocks, parameters, variables, and configuration blocks with very low thresholds.

## Control Flow
Many `RUN` lines select threshold combinations. The source presents functions designed to trip one or more metrics, and `CHECK-MESSAGES` confirms each reported count.

## Dependencies
The file depends on LLVM's lit substitutions and the clang-tidy test harness, primarily `%check_clang_tidy` or a direct `clang-tidy` invocation from its `RUN` lines. It also depends on Clang parsing the local C/C++ fixture declarations in this file. Relevant command/configuration fragments include: `RUN:     -config='{CheckOptions: { \` `RUN:     -config='{CheckOptions: { \`

## Integration Points
This source is integrated as a clang-tools-extra lit regression test for `readability-function-size`. It is not production library code; its API is the expected diagnostics and fix-it output consumed by FileCheck through `CHECK-MESSAGES`, `CHECK-FIXES`, `CHECK-NOTES`, and related suffixes. Changes to the corresponding clang-tidy checker should update this file when matcher behavior, diagnostic wording, or replacement text intentionally changes.

## Risks
Function-size metrics are sensitive to AST traversal choices and source locations. Lambdas, local classes, macros, templates, and empty statements can make counts surprising or unstable.

## Test/Build Signals
Build/test success is a passing lit run of the declared command(s): `%check_clang_tidy %s readability-function-size %t -- \` `-config='{CheckOptions: { \` `readability-function-size.LineThreshold: 0, \`. This file contains 17 `RUN` command(s), 138 message checks, 0 fix checks, and 0 note checks. A useful failure signal is a mismatch in warning text, diagnostic line/column, or rewritten source after `%check_clang_tidy` applies fixes.
