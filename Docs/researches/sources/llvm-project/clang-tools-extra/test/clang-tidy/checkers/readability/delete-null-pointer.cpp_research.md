# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/readability/delete-null-pointer.cpp

## Purpose
This test verifies `readability-delete-null-pointer`, which removes redundant null checks before `delete` because deleting a null pointer is already safe.

## Important APIs/Data Structures
Fixtures use raw pointers, template structs, instantiated and non-instantiated templates, pointer aliases, nested `if` statements, comments, and delayed template parsing suppression.

## Control Flow
The test presents `if (p) delete p;` and equivalent forms, validates warnings, and checks fixes that remove the conditional while preserving the delete statement and surrounding code.

## Dependencies
The file depends on LLVM's lit substitutions and the clang-tidy test harness, primarily `%check_clang_tidy` or a direct `clang-tidy` invocation from its `RUN` lines. It also depends on Clang parsing the local C/C++ fixture declarations in this file and the headers included by the fixture. Relevant command/configuration fragments include: `RUN: %check_clang_tidy %s readability-delete-null-pointer %t -- -- -fno-delayed-template-parsing`

## Integration Points
This source is integrated as a clang-tools-extra lit regression test for `readability-delete-null-pointer`. It is not production library code; its API is the expected diagnostics and fix-it output consumed by FileCheck through `CHECK-MESSAGES`, `CHECK-FIXES`, `CHECK-NOTES`, and related suffixes. Changes to the corresponding clang-tidy checker should update this file when matcher behavior, diagnostic wording, or replacement text intentionally changes.

## Risks
The check must prove the guarded statement is only a delete of the checked pointer. Templates, comments, compound statements, side-effecting conditions, and non-instantiated code can make range selection unsafe.

## Test/Build Signals
Build/test success is a passing lit run of the declared command(s): `%check_clang_tidy %s readability-delete-null-pointer %t -- -- -fno-delayed-template-parsing`. This file contains 1 `RUN` command(s), 12 message checks, 32 fix checks, and 0 note checks. A useful failure signal is a mismatch in warning text, diagnostic line/column, or rewritten source after `%check_clang_tidy` applies fixes.
