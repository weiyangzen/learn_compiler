# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/readability/else-after-return-no-warn.cpp

## Purpose
This option test verifies `WarnOnUnfixable: false` behavior for `readability-else-after-return`, especially lifetime-sensitive cases.

## Important APIs/Data Structures
The file uses helper `h(int)`, condition variables, references, and configuration that suppresses unfixable warnings.

## Control Flow
The harness runs with a custom config and expects diagnostics/fixes only for refactorable patterns. Lifetime-extension examples act as negative or limited-warning coverage.

## Dependencies
The file depends on LLVM's lit substitutions and the clang-tidy test harness, primarily `%check_clang_tidy` or a direct `clang-tidy` invocation from its `RUN` lines. It also depends on Clang parsing the local C/C++ fixture declarations in this file. Relevant command/configuration fragments include: `RUN:     -config='{CheckOptions: { \`

## Integration Points
This source is integrated as a clang-tools-extra lit regression test for `readability-else-after-return`. It is not production library code; its API is the expected diagnostics and fix-it output consumed by FileCheck through `CHECK-MESSAGES`, `CHECK-FIXES`, `CHECK-NOTES`, and related suffixes. Changes to the corresponding clang-tidy checker should update this file when matcher behavior, diagnostic wording, or replacement text intentionally changes.

## Risks
Unfixable warnings can be noisy when a safe fix cannot be generated. The check must not emit diagnostics that the selected policy says to suppress.

## Test/Build Signals
Build/test success is a passing lit run of the declared command(s): `%check_clang_tidy %s readability-else-after-return %t -- \` `-config='{CheckOptions: { \` `readability-else-after-return.WarnOnUnfixable: false, \`. This file contains 4 `RUN` command(s), 3 message checks, 3 fix checks, and 0 note checks. A useful failure signal is a mismatch in warning text, diagnostic line/column, or rewritten source after `%check_clang_tidy` applies fixes.
