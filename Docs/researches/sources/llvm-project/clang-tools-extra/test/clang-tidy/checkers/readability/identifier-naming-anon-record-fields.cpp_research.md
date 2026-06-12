# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/readability/identifier-naming-anon-record-fields.cpp

## Purpose
This C++20 test validates `readability-identifier-naming.CheckAnonFieldInParent`, ensuring fields inside anonymous unions are classified according to their parent context.

## Important APIs/Data Structures
The configuration defines many naming categories: global variables, constants, pointers, class members by access, local/static variables, prefixes, suffixes, and case styles. Anonymous unions at namespace, class, and local scope are the data model.

## Control Flow
The file declares anonymous unions in global, namespace, anonymous namespace, public/protected/private class, and local scopes. Each field that violates the parent-derived naming rule has a warning and fix expectation.

## Dependencies
The file depends on LLVM's lit substitutions and the clang-tidy test harness, primarily `%check_clang_tidy` or a direct `clang-tidy` invocation from its `RUN` lines. It also depends on Clang parsing the local C/C++ fixture declarations in this file. Relevant command/configuration fragments include: `RUN: %check_clang_tidy -std=c++20-or-later %s readability-identifier-naming %t -- \` `RUN:   -config='{CheckOptions: { \`

## Integration Points
This source is integrated as a clang-tools-extra lit regression test for `readability-identifier-naming`. It is not production library code; its API is the expected diagnostics and fix-it output consumed by FileCheck through `CHECK-MESSAGES`, `CHECK-FIXES`, `CHECK-NOTES`, and related suffixes. Changes to the corresponding clang-tidy checker should update this file when matcher behavior, diagnostic wording, or replacement text intentionally changes.

## Risks
Anonymous record fields lack their own named record context, so classification must come from the containing scope. Misclassification causes either wrong fixes or missed diagnostics for access-specific rules.

## Test/Build Signals
Build/test success is a passing lit run of the declared command(s): `%check_clang_tidy -std=c++20-or-later %s readability-identifier-naming %t -- \` `-config='{CheckOptions: { \` `readability-identifier-naming.CheckAnonFieldInParent: true, \`. This file contains 34 `RUN` command(s), 27 message checks, 27 fix checks, and 0 note checks. A useful failure signal is a mismatch in warning text, diagnostic line/column, or rewritten source after `%check_clang_tidy` applies fixes.
