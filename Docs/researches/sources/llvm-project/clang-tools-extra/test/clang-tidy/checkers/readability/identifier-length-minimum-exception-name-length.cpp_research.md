# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/readability/identifier-length-minimum-exception-name-length.cpp

## Purpose
This option test verifies `MinimumExceptionNameLength` for `readability-identifier-length`.

## Important APIs/Data Structures
It uses a simple exception type, catch variables, `-fexceptions`, and threshold value `4`.

## Control Flow
A catch variable shorter than the configured minimum receives a warning while longer exception names are accepted.

## Dependencies
The file depends on LLVM's lit substitutions and the clang-tidy test harness, primarily `%check_clang_tidy` or a direct `clang-tidy` invocation from its `RUN` lines. It also depends on Clang parsing the local C/C++ fixture declarations in this file. Relevant command/configuration fragments include: `RUN: -config='{CheckOptions: {readability-identifier-length.MinimumExceptionNameLength: 4}}' \`

## Integration Points
This source is integrated as a clang-tools-extra lit regression test for `readability-identifier-length`. It is not production library code; its API is the expected diagnostics and fix-it output consumed by FileCheck through `CHECK-MESSAGES`, `CHECK-FIXES`, `CHECK-NOTES`, and related suffixes. Changes to the corresponding clang-tidy checker should update this file when matcher behavior, diagnostic wording, or replacement text intentionally changes.

## Risks
Exception-specific minimums must override the generic variable threshold only for catch declarations.

## Test/Build Signals
Build/test success is a passing lit run of the declared command(s): `%check_clang_tidy %s readability-identifier-length %t \` `-config='{CheckOptions: {readability-identifier-length.MinimumExceptionNameLength: 4}}' \` `-- -fexceptions`. This file contains 3 `RUN` command(s), 1 message checks, 0 fix checks, and 0 note checks. A useful failure signal is a mismatch in warning text, diagnostic line/column, or rewritten source after `%check_clang_tidy` applies fixes.
