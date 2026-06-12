# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/readability/function-cognitive-complexity-flags.cpp

## Purpose
This option matrix test validates flags for `readability-function-cognitive-complexity`, especially whether macros and diagnostic details are included.

## Important APIs/Data Structures
It uses `Threshold`, macro bodies such as `MacroOfComplexity10`, `DescribeBasicIncrements`, `IgnoreMacros`, and check suffixes for different configurations.

## Control Flow
Multiple `RUN` lines rerun the same source with different option combinations. The expected notes change depending on whether macro complexity and explanatory increments are enabled.

## Dependencies
The file depends on LLVM's lit substitutions and the clang-tidy test harness, primarily `%check_clang_tidy` or a direct `clang-tidy` invocation from its `RUN` lines. It also depends on Clang parsing the local C/C++ fixture declarations in this file. Relevant command/configuration fragments include: `RUN:   -config='{CheckOptions: \` `RUN:   -config='{CheckOptions: \` `RUN:   -config='{CheckOptions: \`

## Integration Points
This source is integrated as a clang-tools-extra lit regression test for `readability-function-cognitive-complexity`. It is not production library code; its API is the expected diagnostics and fix-it output consumed by FileCheck through `CHECK-MESSAGES`, `CHECK-FIXES`, `CHECK-NOTES`, and related suffixes. Changes to the corresponding clang-tidy checker should update this file when matcher behavior, diagnostic wording, or replacement text intentionally changes.

## Risks
Complexity reporting is partly diagnostic UX: option changes must not alter the underlying score unexpectedly. Macro accounting can easily double-count or hide increments.

## Test/Build Signals
Build/test success is a passing lit run of the declared command(s): `%check_clang_tidy %s readability-function-cognitive-complexity %t -- \` `-config='{CheckOptions: \` `{readability-function-cognitive-complexity.Threshold: 0, \`. This file contains 13 `RUN` command(s), 0 message checks, 0 fix checks, and 9 note checks. A useful failure signal is a mismatch in warning text, diagnostic line/column, or rewritten source after `%check_clang_tidy` applies fixes.
