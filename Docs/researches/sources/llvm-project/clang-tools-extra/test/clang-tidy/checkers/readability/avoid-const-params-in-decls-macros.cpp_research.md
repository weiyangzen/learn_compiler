# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/readability/avoid-const-params-in-decls-macros.cpp

## Purpose
This macro-focused test verifies that `readability-avoid-const-params-in-decls` can diagnose top-level `const` on by-value declaration parameters even when the spelling comes from macros and `IgnoreMacros` is disabled.

## Important APIs/Data Structures
The core fixtures are token-pasting macro `CONCAT`, parameter macro `CONST_INT_PARAM`, and declaration-building macro `DECLARE_FUNCTION_WITH_ARG`. They feed ordinary free-function and member-function declarations.

## Control Flow
The lit invocation passes `IgnoreMacros: false`, then the declarations intentionally place visible and macro-expanded top-level `const` in parameter positions. `CHECK-MESSAGES` and `CHECK-FIXES` validate that the check can remove the redundant qualifier when the macro spelling is editable.

## Dependencies
The file depends on LLVM's lit substitutions and the clang-tidy test harness, primarily `%check_clang_tidy` or a direct `clang-tidy` invocation from its `RUN` lines. It also depends on Clang parsing the local C/C++ fixture declarations in this file. Relevant command/configuration fragments include: `RUN:   -config="{CheckOptions: {readability-avoid-const-params-in-decls.IgnoreMacros: false}}"`

## Integration Points
This source is integrated as a clang-tools-extra lit regression test for `readability-avoid-const-params-in-decls`. It is not production library code; its API is the expected diagnostics and fix-it output consumed by FileCheck through `CHECK-MESSAGES`, `CHECK-FIXES`, `CHECK-NOTES`, and related suffixes. Changes to the corresponding clang-tidy checker should update this file when matcher behavior, diagnostic wording, or replacement text intentionally changes.

## Risks
Macro locations are fragile because the diagnostic engine must distinguish removable tokens from expansions that cannot be safely rewritten. Rewriting a macro body or a token-pasted spelling can affect more call sites than the single declaration shown here.

## Test/Build Signals
Build/test success is a passing lit run of the declared command(s): `%check_clang_tidy %s readability-avoid-const-params-in-decls %t -- \` `-config="{CheckOptions: {readability-avoid-const-params-in-decls.IgnoreMacros: false}}"`. This file contains 2 `RUN` command(s), 3 message checks, 3 fix checks, and 0 note checks. A useful failure signal is a mismatch in warning text, diagnostic line/column, or rewritten source after `%check_clang_tidy` applies fixes.
