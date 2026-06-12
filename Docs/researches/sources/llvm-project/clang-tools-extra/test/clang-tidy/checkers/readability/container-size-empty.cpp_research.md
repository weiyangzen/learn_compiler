# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/readability/container-size-empty.cpp

## Purpose
This is the comprehensive test for `readability-container-size-empty`, which replaces emptiness checks based on `size()` or `length()` and default-object comparison with clearer `empty()` calls.

## Important APIs/Data Structures
It declares minimal `std::vector`, `std::set`, string-related surfaces, custom containers, private `empty()` cases, boolean and enum size returns, derived containers, smart pointers, templates, and excluded comparison types.

## Control Flow
The file starts with local container models, then exercises equality, inequality, relational comparisons with zero or one, string length, temporaries, methods, templates, aliases, and negative examples. Fix checks validate `empty()` or `!empty()` rewrites.

## Dependencies
The file depends on LLVM's lit substitutions and the clang-tidy test harness, primarily `%check_clang_tidy` or a direct `clang-tidy` invocation from its `RUN` lines. It also depends on Clang parsing the local C/C++ fixture declarations in this file and the headers included by the fixture. Relevant command/configuration fragments include: `RUN: %check_clang_tidy -std=c++14-or-later %s readability-container-size-empty %t -- \` `RUN: -config="{CheckOptions: {readability-container-size-empty.ExcludedComparisonTypes: '::std::array;::IgnoredDummyType'}}" \` `RUN: -- -fno-delayed-template-parsing`

## Integration Points
This source is integrated as a clang-tools-extra lit regression test for `readability-container-size-empty`. It is not production library code; its API is the expected diagnostics and fix-it output consumed by FileCheck through `CHECK-MESSAGES`, `CHECK-FIXES`, `CHECK-NOTES`, and related suffixes. Changes to the corresponding clang-tidy checker should update this file when matcher behavior, diagnostic wording, or replacement text intentionally changes.

## Risks
A safe rewrite requires accessible `empty()`, boolean semantics, and no meaningful non-emptiness count beyond zero. Private methods, excluded types, arithmetic size uses, overloaded operators, and template dependence are the main traps.

## Test/Build Signals
Build/test success is a passing lit run of the declared command(s): `%check_clang_tidy -std=c++14-or-later %s readability-container-size-empty %t -- \` `-config="{CheckOptions: {readability-container-size-empty.ExcludedComparisonTypes: '::std::array;::IgnoredDummyType'}}" \` `-- -fno-delayed-template-parsing`. This file contains 3 `RUN` command(s), 123 message checks, 128 fix checks, and 0 note checks. A useful failure signal is a mismatch in warning text, diagnostic line/column, or rewritten source after `%check_clang_tidy` applies fixes.
