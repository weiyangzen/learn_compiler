# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/readability/identifier-length.cpp

## Purpose
This is the baseline test for `readability-identifier-length`, validating short-name diagnostics and default exceptions for variables, parameters, loop counters, and catch variables.

## Important APIs/Data Structures
Fixtures include exception structs, helper functions, short and long locals, parameters, ignored variable regex `^[xy]$`, loop counters, and catch variables under `-fexceptions`.

## Control Flow
The source places short identifiers in contexts that should warn and contexts allowed by defaults or config. `CHECK-MESSAGES` confirms the exact declarations selected.

## Dependencies
The file depends on LLVM's lit substitutions and the clang-tidy test harness, primarily `%check_clang_tidy` or a direct `clang-tidy` invocation from its `RUN` lines. It also depends on Clang parsing the local C/C++ fixture declarations in this file. Relevant command/configuration fragments include: `RUN: -config='{CheckOptions: \`

## Integration Points
This source is integrated as a clang-tools-extra lit regression test for `readability-identifier-length`. It is not production library code; its API is the expected diagnostics and fix-it output consumed by FileCheck through `CHECK-MESSAGES`, `CHECK-FIXES`, `CHECK-NOTES`, and related suffixes. Changes to the corresponding clang-tidy checker should update this file when matcher behavior, diagnostic wording, or replacement text intentionally changes.

## Risks
Identifier-length policy is context-sensitive. A single generic rule would over-warn on accepted idioms like loop counters or configured names.

## Test/Build Signals
Build/test success is a passing lit run of the declared command(s): `%check_clang_tidy %s readability-identifier-length %t \` `-config='{CheckOptions: \` `{readability-identifier-length.IgnoredVariableNames: "^[xy]$"}}' \`. This file contains 4 `RUN` command(s), 5 message checks, 0 fix checks, and 0 note checks. A useful failure signal is a mismatch in warning text, diagnostic line/column, or rewritten source after `%check_clang_tidy` applies fixes.
