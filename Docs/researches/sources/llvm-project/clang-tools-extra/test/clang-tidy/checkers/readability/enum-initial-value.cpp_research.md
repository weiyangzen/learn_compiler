# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/readability/enum-initial-value.cpp

## Purpose
This C++ companion test verifies `readability-enum-initial-value` on scoped `enum class` declarations.

## Important APIs/Data Structures
The fixtures are `enum class EError`, `ENone`, `EFirst`, and `EAll`, representing missing, partial, and complete initializer coverage.

## Control Flow
The single clang-tidy run checks that scoped enum diagnostics and fixes mirror the C enum policy where applicable.

## Dependencies
The file depends on LLVM's lit substitutions and the clang-tidy test harness, primarily `%check_clang_tidy` or a direct `clang-tidy` invocation from its `RUN` lines. It also depends on Clang parsing the local C/C++ fixture declarations in this file.

## Integration Points
This source is integrated as a clang-tools-extra lit regression test for `readability-enum-initial-value`. It is not production library code; its API is the expected diagnostics and fix-it output consumed by FileCheck through `CHECK-MESSAGES`, `CHECK-FIXES`, `CHECK-NOTES`, and related suffixes. Changes to the corresponding clang-tidy checker should update this file when matcher behavior, diagnostic wording, or replacement text intentionally changes.

## Risks
Scoped enums have stronger type semantics but the same enumerator value ordering concerns. Fixes must not disturb class enum syntax.

## Test/Build Signals
Build/test success is a passing lit run of the declared command(s): `%check_clang_tidy %s readability-enum-initial-value %t`. This file contains 1 `RUN` command(s), 2 message checks, 1 fix checks, and 0 note checks. A useful failure signal is a mismatch in warning text, diagnostic line/column, or rewritten source after `%check_clang_tidy` applies fixes.
