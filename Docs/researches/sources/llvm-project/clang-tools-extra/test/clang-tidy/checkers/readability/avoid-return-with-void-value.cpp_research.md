# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/readability/avoid-return-with-void-value.cpp

## Purpose
This test covers `readability-avoid-return-with-void-value`, which flags `return expr;` in functions whose return type is `void` and rewrites the code into an expression statement followed by a plain return when needed.

## Important APIs/Data Structures
Fixtures include plain void functions, typed aliases for `void`, templates returning `void`, casts to `void`, comments around return operands, a macro return, and strict versus lenient mode check suffixes.

## Control Flow
Multiple `RUN` lines exercise default behavior, macro inclusion, and lenient mode. Functions `f2` onward present standalone returns, single-line conditional returns, template calls, aliased void return types, and comment-sensitive fix-it cases.

## Dependencies
The file depends on LLVM's lit substitutions and the clang-tidy test harness, primarily `%check_clang_tidy` or a direct `clang-tidy` invocation from its `RUN` lines. It also depends on Clang parsing the local C/C++ fixture declarations in this file. Relevant command/configuration fragments include: `RUN:     -- -config="{CheckOptions: [{key: readability-avoid-return-with-void-value.IgnoreMacros, value: false}]}" \` `RUN:     -- -config="{CheckOptions: [{key: readability-avoid-return-with-void-value.StrictMode, value: false}]}" \`

## Integration Points
This source is integrated as a clang-tools-extra lit regression test for `readability-avoid-return-with-void-value`. It is not production library code; its API is the expected diagnostics and fix-it output consumed by FileCheck through `CHECK-MESSAGES`, `CHECK-FIXES`, `CHECK-NOTES`, and related suffixes. Changes to the corresponding clang-tidy checker should update this file when matcher behavior, diagnostic wording, or replacement text intentionally changes.

## Risks
Fixes can change control flow if an expression statement is emitted without a following `return` in non-tail positions. Comment preservation, single-line `if` bracing, macro suppression, and dependent return types are the high-risk cases.

## Test/Build Signals
Build/test success is a passing lit run of the declared command(s): `%check_clang_tidy %s readability-avoid-return-with-void-value %t` `%check_clang_tidy -check-suffixes=,INCLUDE-MACROS %s readability-avoid-return-with-void-value %t \` `-- -config="{CheckOptions: [{key: readability-avoid-return-with-void-value.IgnoreMacros, value: false}]}" \`. This file contains 7 `RUN` command(s), 18 message checks, 16 fix checks, and 0 note checks. A useful failure signal is a mismatch in warning text, diagnostic line/column, or rewritten source after `%check_clang_tidy` applies fixes.
