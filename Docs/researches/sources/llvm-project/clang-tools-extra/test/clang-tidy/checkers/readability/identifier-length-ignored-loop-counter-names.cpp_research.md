# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/readability/identifier-length-ignored-loop-counter-names.cpp

## Purpose
This test verifies that configured loop counter names are exempt from `readability-identifier-length` diagnostics.

## Important APIs/Data Structures
The key option is `IgnoredLoopCounterNames: ^[ijk]$`, used with ordinary `for` loops and helper calls.

## Control Flow
Loops using `i`, `j`, or `k` act as allowed counters, while another short loop-related name triggers the expected warning.

## Dependencies
The file depends on LLVM's lit substitutions and the clang-tidy test harness, primarily `%check_clang_tidy` or a direct `clang-tidy` invocation from its `RUN` lines. It also depends on Clang parsing the local C/C++ fixture declarations in this file. Relevant command/configuration fragments include: `RUN: -config='{CheckOptions: {readability-identifier-length.IgnoredLoopCounterNames: "^[ijk]$"}}' \`

## Integration Points
This source is integrated as a clang-tools-extra lit regression test for `readability-identifier-length`. It is not production library code; its API is the expected diagnostics and fix-it output consumed by FileCheck through `CHECK-MESSAGES`, `CHECK-FIXES`, `CHECK-NOTES`, and related suffixes. Changes to the corresponding clang-tidy checker should update this file when matcher behavior, diagnostic wording, or replacement text intentionally changes.

## Risks
The check must recognize loop-counter roles rather than blindly accepting every local variable with an ignored spelling outside loop control.

## Test/Build Signals
Build/test success is a passing lit run of the declared command(s): `%check_clang_tidy %s readability-identifier-length %t \` `-config='{CheckOptions: {readability-identifier-length.IgnoredLoopCounterNames: "^[ijk]$"}}' \` `-- -fexceptions`. This file contains 3 `RUN` command(s), 1 message checks, 0 fix checks, and 0 note checks. A useful failure signal is a mismatch in warning text, diagnostic line/column, or rewritten source after `%check_clang_tidy` applies fixes.
