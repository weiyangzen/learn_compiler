# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/readability/identifier-naming-default-none.cpp

## Purpose
This companion test verifies that an empty `readability-identifier-naming` configuration leaves all naming categories unconstrained.

## Important APIs/Data Structures
The same broad identifier surfaces appear as in the lower-case test: macros, globals, records, fields, templates, functions, parameters, variables, and instantiations.

## Control Flow
The run passes an empty `CheckOptions` map and expects no diagnostics or fixes, despite mixed naming styles in the source.

## Dependencies
The file depends on LLVM's lit substitutions and the clang-tidy test harness, primarily `%check_clang_tidy` or a direct `clang-tidy` invocation from its `RUN` lines. It also depends on Clang parsing the local C/C++ fixture declarations in this file. Relevant command/configuration fragments include: `RUN:   -config='{CheckOptions: {}}' \` `RUN:   -- -fno-delayed-template-parsing`

## Integration Points
This source is integrated as a clang-tools-extra lit regression test for `readability-identifier-naming`. It is not production library code; its API is the expected diagnostics and fix-it output consumed by FileCheck through `CHECK-MESSAGES`, `CHECK-FIXES`, `CHECK-NOTES`, and related suffixes. Changes to the corresponding clang-tidy checker should update this file when matcher behavior, diagnostic wording, or replacement text intentionally changes.

## Risks
The check must not invent a default style when none is configured. Otherwise projects enabling the check without options would receive unexpected churn.

## Test/Build Signals
Build/test success is a passing lit run of the declared command(s): `%check_clang_tidy %s readability-identifier-naming %t -- \` `-config='{CheckOptions: {}}' \` `-- -fno-delayed-template-parsing`. This file contains 3 `RUN` command(s), 0 message checks, 0 fix checks, and 0 note checks. A useful failure signal is a mismatch in warning text, diagnostic line/column, or rewritten source after `%check_clang_tidy` applies fixes.
