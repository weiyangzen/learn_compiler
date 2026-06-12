# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/readability/identifier-naming-default-lower.cpp

## Purpose
This test verifies that `readability-identifier-naming.DefaultCase: lower_case` supplies a fallback naming rule for categories without more specific configuration.

## Important APIs/Data Structures
Fixtures include macros, globals, structs, fields, templates, functions, arguments, variables, and explicit instantiations in both violating and already-lower-case forms.

## Control Flow
The configured run applies the default lower-case rule broadly. `CHECK-MESSAGES` and `CHECK-FIXES` validate renames for uppercase-leading identifiers and no diagnostics for already compliant spellings.

## Dependencies
The file depends on LLVM's lit substitutions and the clang-tidy test harness, primarily `%check_clang_tidy` or a direct `clang-tidy` invocation from its `RUN` lines. It also depends on Clang parsing the local C/C++ fixture declarations in this file. Relevant command/configuration fragments include: `RUN:   -config='{CheckOptions: { \` `RUN:   -- -fno-delayed-template-parsing`

## Integration Points
This source is integrated as a clang-tools-extra lit regression test for `readability-identifier-naming`. It is not production library code; its API is the expected diagnostics and fix-it output consumed by FileCheck through `CHECK-MESSAGES`, `CHECK-FIXES`, `CHECK-NOTES`, and related suffixes. Changes to the corresponding clang-tidy checker should update this file when matcher behavior, diagnostic wording, or replacement text intentionally changes.

## Risks
Default naming policy must fill only unset categories without overriding category-specific rules. Broad fallback fixes can touch many declaration and use sites, so consistency matters.

## Test/Build Signals
Build/test success is a passing lit run of the declared command(s): `%check_clang_tidy %s readability-identifier-naming %t -- \` `-config='{CheckOptions: { \` `readability-identifier-naming.DefaultCase: "lower_case", \`. This file contains 5 `RUN` command(s), 10 message checks, 10 fix checks, and 0 note checks. A useful failure signal is a mismatch in warning text, diagnostic line/column, or rewritten source after `%check_clang_tidy` applies fixes.
