# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/readability/identifier-naming-bugfix-name-conflicts.cpp

## Purpose
This regression test checks that `readability-identifier-naming` avoids producing replacement names that conflict with keywords, macros, or invalid generated identifiers.

## Important APIs/Data Structures
Fixtures include parameters named `Break`, `Foo`, and `_0Bad`, a macro named `foo`, and lower-case parameter naming configuration.

## Control Flow
The check proposes lower-case fixes where possible, while expected diagnostics/fixes confirm conflict handling around reserved words and macro names.

## Dependencies
The file depends on LLVM's lit substitutions and the clang-tidy test harness, primarily `%check_clang_tidy` or a direct `clang-tidy` invocation from its `RUN` lines. It also depends on Clang parsing the local C/C++ fixture declarations in this file. Relevant command/configuration fragments include: `RUN:   -config='{CheckOptions: { \`

## Integration Points
This source is integrated as a clang-tools-extra lit regression test for `readability-identifier-naming`. It is not production library code; its API is the expected diagnostics and fix-it output consumed by FileCheck through `CHECK-MESSAGES`, `CHECK-FIXES`, `CHECK-NOTES`, and related suffixes. Changes to the corresponding clang-tidy checker should update this file when matcher behavior, diagnostic wording, or replacement text intentionally changes.

## Risks
Identifier renaming can create uncompilable source if the new spelling is a keyword, macro, or reserved-looking identifier. This file protects conflict-avoidance logic.

## Test/Build Signals
Build/test success is a passing lit run of the declared command(s): `%check_clang_tidy %s readability-identifier-naming %t -- \` `-config='{CheckOptions: { \` `readability-identifier-naming.ParameterCase: lower_case \`. This file contains 4 `RUN` command(s), 3 message checks, 6 fix checks, and 0 note checks. A useful failure signal is a mismatch in warning text, diagnostic line/column, or rewritten source after `%check_clang_tidy` applies fixes.
