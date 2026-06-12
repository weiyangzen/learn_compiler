# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/readability/const-return-type-macros.cpp

## Purpose
This macro-specific test verifies that `readability-const-return-type` diagnoses const-qualified non-class return types when the spelling appears through macros and macro checking is enabled.

## Important APIs/Data Structures
The fixtures are `CONCAT`, `CONSTINT`, `CONST`, and `CREATE_FUNCTION` macros that build return types and declarations.

## Control Flow
The `RUN` line enables `IgnoreMacros: false`. Macro-produced function declarations are checked for redundant top-level `const` return types, with diagnostics but no fix expectations where macro rewriting would be unsafe.

## Dependencies
The file depends on LLVM's lit substitutions and the clang-tidy test harness, primarily `%check_clang_tidy` or a direct `clang-tidy` invocation from its `RUN` lines. It also depends on Clang parsing the local C/C++ fixture declarations in this file. Relevant command/configuration fragments include: `RUN: %check_clang_tidy -std=c++14-or-later %s readability-const-return-type %t -- \` `RUN:   -config="{CheckOptions: {readability-const-return-type.IgnoreMacros: false}}"`

## Integration Points
This source is integrated as a clang-tools-extra lit regression test for `readability-const-return-type`. It is not production library code; its API is the expected diagnostics and fix-it output consumed by FileCheck through `CHECK-MESSAGES`, `CHECK-FIXES`, `CHECK-NOTES`, and related suffixes. Changes to the corresponding clang-tidy checker should update this file when matcher behavior, diagnostic wording, or replacement text intentionally changes.

## Risks
Macro-generated return types can share definitions across many declarations. The check must report accurately without offering edits that would corrupt macro definitions or unrelated users.

## Test/Build Signals
Build/test success is a passing lit run of the declared command(s): `%check_clang_tidy -std=c++14-or-later %s readability-const-return-type %t -- \` `-config="{CheckOptions: {readability-const-return-type.IgnoreMacros: false}}"`. This file contains 2 `RUN` command(s), 4 message checks, 0 fix checks, and 0 note checks. A useful failure signal is a mismatch in warning text, diagnostic line/column, or rewritten source after `%check_clang_tidy` applies fixes.
