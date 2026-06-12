# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/readability/else-after-return-cxx20.cpp

## Purpose
This C++20 test verifies `readability-else-after-return` on modern `if` syntax and initialization forms.

## Important APIs/Data Structures
The fixtures use ordinary functions, variables named `_`, and C++20 syntax accepted under `-std=c++20-or-later`.

## Control Flow
The source places `else` blocks after branches that return. Expected fixes remove unnecessary `else` nesting while keeping declarations and following statements valid.

## Dependencies
The file depends on LLVM's lit substitutions and the clang-tidy test harness, primarily `%check_clang_tidy` or a direct `clang-tidy` invocation from its `RUN` lines. It also depends on Clang parsing the local C/C++ fixture declarations in this file. Relevant command/configuration fragments include: `RUN: %check_clang_tidy -std=c++20-or-later %s readability-else-after-return %t`

## Integration Points
This source is integrated as a clang-tools-extra lit regression test for `readability-else-after-return`. It is not production library code; its API is the expected diagnostics and fix-it output consumed by FileCheck through `CHECK-MESSAGES`, `CHECK-FIXES`, `CHECK-NOTES`, and related suffixes. Changes to the corresponding clang-tidy checker should update this file when matcher behavior, diagnostic wording, or replacement text intentionally changes.

## Risks
Refactoring an `else` can change scope for condition variables or init-statement variables. C++20 syntax raises the chance of invalid scope extension.

## Test/Build Signals
Build/test success is a passing lit run of the declared command(s): `%check_clang_tidy -std=c++20-or-later %s readability-else-after-return %t`. This file contains 1 `RUN` command(s), 8 message checks, 8 fix checks, and 0 note checks. A useful failure signal is a mismatch in warning text, diagnostic line/column, or rewritten source after `%check_clang_tidy` applies fixes.
