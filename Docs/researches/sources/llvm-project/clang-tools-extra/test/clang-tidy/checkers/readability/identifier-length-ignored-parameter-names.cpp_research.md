# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/readability/identifier-length-ignored-parameter-names.cpp

## Purpose
This option test verifies `IgnoredParameterNames` for `readability-identifier-length`.

## Important APIs/Data Structures
The test is a short function signature with parameters `a`, `b`, and `c`, plus regex `^[ab]$`.

## Control Flow
The harness expects parameters matching the ignore regex to be accepted and the remaining short parameter to be diagnosed.

## Dependencies
The file depends on LLVM's lit substitutions and the clang-tidy test harness, primarily `%check_clang_tidy` or a direct `clang-tidy` invocation from its `RUN` lines. It also depends on Clang parsing the local C/C++ fixture declarations in this file. Relevant command/configuration fragments include: `RUN: -config='{CheckOptions: {readability-identifier-length.IgnoredParameterNames: "^[ab]$"}}' \`

## Integration Points
This source is integrated as a clang-tools-extra lit regression test for `readability-identifier-length`. It is not production library code; its API is the expected diagnostics and fix-it output consumed by FileCheck through `CHECK-MESSAGES`, `CHECK-FIXES`, `CHECK-NOTES`, and related suffixes. Changes to the corresponding clang-tidy checker should update this file when matcher behavior, diagnostic wording, or replacement text intentionally changes.

## Risks
Parameter-specific ignores must not leak into variable, loop counter, or exception name handling.

## Test/Build Signals
Build/test success is a passing lit run of the declared command(s): `%check_clang_tidy %s readability-identifier-length %t \` `-config='{CheckOptions: {readability-identifier-length.IgnoredParameterNames: "^[ab]$"}}' \` `-- -fexceptions`. This file contains 3 `RUN` command(s), 1 message checks, 0 fix checks, and 0 note checks. A useful failure signal is a mismatch in warning text, diagnostic line/column, or rewritten source after `%check_clang_tidy` applies fixes.
