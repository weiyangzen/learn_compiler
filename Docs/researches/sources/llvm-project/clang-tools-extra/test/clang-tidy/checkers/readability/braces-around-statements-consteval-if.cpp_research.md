# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/readability/braces-around-statements-consteval-if.cpp

## Purpose
This C++23 regression test proves that `readability-braces-around-statements` leaves `if consteval` forms alone when they are already acceptable or unsupported for fixing.

## Important APIs/Data Structures
The file uses `constexpr` helper functions and `if consteval`, including negated and simple forms.

## Control Flow
The direct `clang-tidy ... | count 0` invocation asserts that no diagnostics are emitted. The test drives only parsing and matching, with no fix-it phase.

## Dependencies
The file depends on LLVM's lit substitutions and the clang-tidy test harness, primarily `%check_clang_tidy` or a direct `clang-tidy` invocation from its `RUN` lines. It also depends on Clang parsing the local C/C++ fixture declarations in this file. Relevant command/configuration fragments include: `RUN: clang-tidy %s -checks='-*,readability-braces-around-statements' -- -std=c++23 | count 0`

## Integration Points
This source is integrated as a clang-tools-extra lit regression test for `readability-braces-around-statements`. It is not production library code; its API is the expected diagnostics and fix-it output consumed by FileCheck through `CHECK-MESSAGES`, `CHECK-FIXES`, `CHECK-NOTES`, and related suffixes. Changes to the corresponding clang-tidy checker should update this file when matcher behavior, diagnostic wording, or replacement text intentionally changes.

## Risks
`if consteval` has distinct grammar from ordinary `if`. Treating it as a normal unbraced branch could create invalid fixes or warnings in compile-time dispatch code.

## Test/Build Signals
Build/test success is a passing lit run of the declared command(s): `clang-tidy %s -checks='-*,readability-braces-around-statements' -- -std=c++23 | count 0`. This file contains 1 `RUN` command(s), 0 message checks, 0 fix checks, and 0 note checks. A useful failure signal is a mismatch in warning text, diagnostic line/column, or rewritten source after `%check_clang_tidy` applies fixes.
