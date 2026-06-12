# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/readability/else-after-return-if-consteval.cpp

## Purpose
This C++23 test checks `readability-else-after-return` around `if consteval`, expecting a diagnostic but no automatic fix.

## Important APIs/Data Structures
The relevant construct is `if consteval` with an `else` after a returning branch.

## Control Flow
The clang-tidy harness runs in C++23 mode and matches the warning. The lack of fix checks records that this syntax is not automatically refactored here.

## Dependencies
The file depends on LLVM's lit substitutions and the clang-tidy test harness, primarily `%check_clang_tidy` or a direct `clang-tidy` invocation from its `RUN` lines. It also depends on Clang parsing the local C/C++ fixture declarations in this file. Relevant command/configuration fragments include: `RUN: %check_clang_tidy -std=c++23-or-later %s readability-else-after-return %t`

## Integration Points
This source is integrated as a clang-tools-extra lit regression test for `readability-else-after-return`. It is not production library code; its API is the expected diagnostics and fix-it output consumed by FileCheck through `CHECK-MESSAGES`, `CHECK-FIXES`, `CHECK-NOTES`, and related suffixes. Changes to the corresponding clang-tidy checker should update this file when matcher behavior, diagnostic wording, or replacement text intentionally changes.

## Risks
`if consteval` has compile-time control-flow semantics and special grammar. Removing its `else` mechanically could produce invalid or semantically different code.

## Test/Build Signals
Build/test success is a passing lit run of the declared command(s): `%check_clang_tidy -std=c++23-or-later %s readability-else-after-return %t`. This file contains 1 `RUN` command(s), 1 message checks, 0 fix checks, and 0 note checks. A useful failure signal is a mismatch in warning text, diagnostic line/column, or rewritten source after `%check_clang_tidy` applies fixes.
