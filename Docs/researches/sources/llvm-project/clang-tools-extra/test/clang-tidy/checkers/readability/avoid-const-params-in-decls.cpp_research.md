# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/readability/avoid-const-params-in-decls.cpp

## Purpose
This is the broad regression test for `readability-avoid-const-params-in-decls`, ensuring that top-level `const` on by-value function declarations is diagnosed while meaningful pointee, reference, definition, overload, and macro cases are preserved.

## Important APIs/Data Structures
It uses free functions `F1` through later numbered declarations, typedefs/aliases, function pointers, lambdas, member declarations, templates, comments, default arguments, and macro expansions as the declaration surface.

## Control Flow
The test lists many declaration forms, marks expected redundant top-level qualifiers with `CHECK-MESSAGES`, and verifies token-level removals through `CHECK-FIXES`. Negative sections keep const-qualified pointees, references, definitions, and locations where a fix would be unsafe.

## Dependencies
The file depends on LLVM's lit substitutions and the clang-tidy test harness, primarily `%check_clang_tidy` or a direct `clang-tidy` invocation from its `RUN` lines. It also depends on Clang parsing the local C/C++ fixture declarations in this file.

## Integration Points
This source is integrated as a clang-tools-extra lit regression test for `readability-avoid-const-params-in-decls`. It is not production library code; its API is the expected diagnostics and fix-it output consumed by FileCheck through `CHECK-MESSAGES`, `CHECK-FIXES`, `CHECK-NOTES`, and related suffixes. Changes to the corresponding clang-tidy checker should update this file when matcher behavior, diagnostic wording, or replacement text intentionally changes.

## Risks
The main risk is confusing top-level parameter qualification with pointer or reference target qualification. Fixes also need to preserve comments, spacing, default arguments, and declaration identity across overloads.

## Test/Build Signals
Build/test success is a passing lit run of the declared command(s): `%check_clang_tidy %s readability-avoid-const-params-in-decls %t`. This file contains 1 `RUN` command(s), 26 message checks, 25 fix checks, and 0 note checks. A useful failure signal is a mismatch in warning text, diagnostic line/column, or rewritten source after `%check_clang_tidy` applies fixes.
