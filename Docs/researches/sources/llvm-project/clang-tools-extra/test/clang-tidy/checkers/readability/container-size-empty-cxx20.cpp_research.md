# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/readability/container-size-empty-cxx20.cpp

## Purpose
This C++20 companion test verifies `readability-container-size-empty` for types with comparison operators synthesized through equality or the spaceship operator.

## Important APIs/Data Structures
It defines a minimal `std::strong_ordering`, `OpEqOnly`, and `HasSpaceshipMem`, each with `size()` and `empty()`.

## Control Flow
The test compares container-like objects against default-constructed temporaries with `!=`. Expected fixes replace those comparisons with `!empty()` calls.

## Dependencies
The file depends on LLVM's lit substitutions and the clang-tidy test harness, primarily `%check_clang_tidy` or a direct `clang-tidy` invocation from its `RUN` lines. It also depends on Clang parsing the local C/C++ fixture declarations in this file. Relevant command/configuration fragments include: `RUN: %check_clang_tidy -std=c++20-or-later %s readability-container-size-empty %t -- -- -fno-delayed-template-parsing`

## Integration Points
This source is integrated as a clang-tools-extra lit regression test for `readability-container-size-empty`. It is not production library code; its API is the expected diagnostics and fix-it output consumed by FileCheck through `CHECK-MESSAGES`, `CHECK-FIXES`, `CHECK-NOTES`, and related suffixes. Changes to the corresponding clang-tidy checker should update this file when matcher behavior, diagnostic wording, or replacement text intentionally changes.

## Risks
C++20 comparison rewriting can make `!=` available indirectly. The check must still identify empty comparisons without assuming only pre-C++20 explicit operators.

## Test/Build Signals
Build/test success is a passing lit run of the declared command(s): `%check_clang_tidy -std=c++20-or-later %s readability-container-size-empty %t -- -- -fno-delayed-template-parsing`. This file contains 1 `RUN` command(s), 2 message checks, 2 fix checks, and 0 note checks. A useful failure signal is a mismatch in warning text, diagnostic line/column, or rewritten source after `%check_clang_tidy` applies fixes.
