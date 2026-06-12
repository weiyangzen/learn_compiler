# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/readability/function-size-variables-c++17.cpp

## Purpose
This C++17 test validates `readability-function-size` variable counting for structured bindings and statement-expression-like macro patterns.

## Important APIs/Data Structures
It uses structured binding declarations, arrays, `auto [x, y]`, and a `SWAP` macro that declares multiple binding variables.

## Control Flow
The run config sets low thresholds, then functions create structured bindings directly and inside macro expansion. Expected diagnostics capture variable-count behavior.

## Dependencies
The file depends on LLVM's lit substitutions and the clang-tidy test harness, primarily `%check_clang_tidy` or a direct `clang-tidy` invocation from its `RUN` lines. It also depends on Clang parsing the local C/C++ fixture declarations in this file. Relevant command/configuration fragments include: `RUN: %check_clang_tidy -std=c++17-or-later %s readability-function-size %t -- -config='{CheckOptions: {readability-function-size.LineThreshold: 0, readability-function-size.StatementThreshold: 0, readability-function-size.BranchThreshold: 0, readability-function-size.ParameterThreshold: 5, readability-function-size.NestingThreshold: 2, readability-function-size.VariableThreshold: 1}}'`

## Integration Points
This source is integrated as a clang-tools-extra lit regression test for `readability-function-size-variables`. It is not production library code; its API is the expected diagnostics and fix-it output consumed by FileCheck through `CHECK-MESSAGES`, `CHECK-FIXES`, `CHECK-NOTES`, and related suffixes. Changes to the corresponding clang-tidy checker should update this file when matcher behavior, diagnostic wording, or replacement text intentionally changes.

## Risks
Structured bindings represent multiple declared names from one syntactic declaration. The check must count them consistently without overcounting macro internals unless policy requires it.

## Test/Build Signals
Build/test success is a passing lit run of the declared command(s): `%check_clang_tidy -std=c++17-or-later %s readability-function-size %t -- -config='{CheckOptions: {readability-function-size.LineThreshold: 0, readability-function-size.StatementThreshold: 0, readability-function-size.BranchThreshold: 0, readability-function-size.ParameterThreshold: 5, readability-function-size.NestingThreshold: 2, readability-function-size.VariableThreshold: 1}}'`. This file contains 1 `RUN` command(s), 8 message checks, 0 fix checks, and 0 note checks. A useful failure signal is a mismatch in warning text, diagnostic line/column, or rewritten source after `%check_clang_tidy` applies fixes.
