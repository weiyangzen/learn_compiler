# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/readability/else-after-return-no-cond-var-refactor.cpp

## Purpose
This option test verifies that `readability-else-after-return` honors `WarnOnConditionVariables: false` by avoiding refactors involving condition-variable scope.

## Important APIs/Data Structures
The configuration uses `WarnOnConditionVariables`, and the code relies on `if` condition declarations whose names may be used in the `else` branch.

## Control Flow
Multiple `RUN` lines pass the option, then examples with condition variables are checked. Diagnostics are limited to cases that remain safe under the disabled warning policy.

## Dependencies
The file depends on LLVM's lit substitutions and the clang-tidy test harness, primarily `%check_clang_tidy` or a direct `clang-tidy` invocation from its `RUN` lines. It also depends on Clang parsing the local C/C++ fixture declarations in this file. Relevant command/configuration fragments include: `RUN:     -config='{CheckOptions: { \`

## Integration Points
This source is integrated as a clang-tools-extra lit regression test for `readability-else-after-return`. It is not production library code; its API is the expected diagnostics and fix-it output consumed by FileCheck through `CHECK-MESSAGES`, `CHECK-FIXES`, `CHECK-NOTES`, and related suffixes. Changes to the corresponding clang-tidy checker should update this file when matcher behavior, diagnostic wording, or replacement text intentionally changes.

## Risks
Moving an `else` body out of an `if` with a condition variable can invalidate references or change lifetimes. This test protects the option that suppresses those risky transformations.

## Test/Build Signals
Build/test success is a passing lit run of the declared command(s): `%check_clang_tidy %s readability-else-after-return %t -- \` `-config='{CheckOptions: { \` `readability-else-after-return.WarnOnConditionVariables: false, \`. This file contains 4 `RUN` command(s), 2 message checks, 0 fix checks, and 0 note checks. A useful failure signal is a mismatch in warning text, diagnostic line/column, or rewritten source after `%check_clang_tidy` applies fixes.
