# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/readability/identifier-length-structured-bindings.cpp

## Purpose
This C++17 test verifies `readability-identifier-length` behavior for structured binding names.

## Important APIs/Data Structures
It defines an aggregate, returns structured data, and binds names such as `f`, `m`, `l`, `_`, `mid`, and `last`.

## Control Flow
The run sets a low line-count threshold, then functions with structured bindings either warn on short binding names or pass because names are ignored/long enough or the scope is short.

## Dependencies
The file depends on LLVM's lit substitutions and the clang-tidy test harness, primarily `%check_clang_tidy` or a direct `clang-tidy` invocation from its `RUN` lines. It also depends on Clang parsing the local C/C++ fixture declarations in this file. Relevant command/configuration fragments include: `RUN: %check_clang_tidy -std=c++17-or-later %s readability-identifier-length %t \` `RUN: -config='{CheckOptions: {readability-identifier-length.LineCountThreshold: 1}}' \`

## Integration Points
This source is integrated as a clang-tools-extra lit regression test for `readability-identifier-length`. It is not production library code; its API is the expected diagnostics and fix-it output consumed by FileCheck through `CHECK-MESSAGES`, `CHECK-FIXES`, `CHECK-NOTES`, and related suffixes. Changes to the corresponding clang-tidy checker should update this file when matcher behavior, diagnostic wording, or replacement text intentionally changes.

## Risks
Structured bindings introduce several identifiers from one declaration. The check must diagnose each binding name independently while respecting `_` and scope-threshold rules.

## Test/Build Signals
Build/test success is a passing lit run of the declared command(s): `%check_clang_tidy -std=c++17-or-later %s readability-identifier-length %t \` `-config='{CheckOptions: {readability-identifier-length.LineCountThreshold: 1}}' \` `-- -fexceptions`. This file contains 3 `RUN` command(s), 3 message checks, 0 fix checks, and 0 note checks. A useful failure signal is a mismatch in warning text, diagnostic line/column, or rewritten source after `%check_clang_tidy` applies fixes.
