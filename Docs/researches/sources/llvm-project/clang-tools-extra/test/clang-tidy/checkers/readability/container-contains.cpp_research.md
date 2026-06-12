# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/readability/container-contains.cpp

## Purpose
This test validates `readability-container-contains`, which replaces membership checks written with `count()` or `find() != end()` by C++20 `contains()` calls.

## Important APIs/Data Structures
`std::map`, `std::set`, `std::unordered_set`, `std::multimap`, aliases, const/reference/rvalue-qualified containers, integer literal suffixes, templates, and custom comparators provide the membership-check surface.

## Control Flow
The file groups tests by positive membership forms, negative membership forms, supported container types, qualified objects, aliases, local variables, and non-rewritten count arithmetic. `CHECK-FIXES` verifies direct and negated `contains()` replacements.

## Dependencies
The file depends on LLVM's lit substitutions and the clang-tidy test harness, primarily `%check_clang_tidy` or a direct `clang-tidy` invocation from its `RUN` lines. It also depends on Clang parsing the local C/C++ fixture declarations in this file and the headers included by the fixture.

## Integration Points
This source is integrated as a clang-tools-extra lit regression test for `readability-container-contains`. It is not production library code; its API is the expected diagnostics and fix-it output consumed by FileCheck through `CHECK-MESSAGES`, `CHECK-FIXES`, `CHECK-NOTES`, and related suffixes. Changes to the corresponding clang-tidy checker should update this file when matcher behavior, diagnostic wording, or replacement text intentionally changes.

## Risks
The check must distinguish boolean membership from actual multiplicity in multi-containers. Comparisons such as `count() >= 2`, arithmetic uses, unusual literal suffixes, and `find()` expressions are the main false-positive risks.

## Test/Build Signals
Build/test success is a passing lit run of the declared command(s): `%check_clang_tidy %s readability-container-contains %t`. This file contains 1 `RUN` command(s), 66 message checks, 70 fix checks, and 0 note checks. A useful failure signal is a mismatch in warning text, diagnostic line/column, or rewritten source after `%check_clang_tidy` applies fixes.
