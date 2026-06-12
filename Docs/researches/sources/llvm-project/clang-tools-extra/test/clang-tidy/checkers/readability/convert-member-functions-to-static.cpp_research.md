# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/readability/convert-member-functions-to-static.cpp

## Purpose
This main test validates `readability-convert-member-functions-to-static`, which diagnoses member functions that do not use instance state and can be made `static`.

## Important APIs/Data Structures
The fixtures include classes with fields, member calls, static calls, virtual-like contexts, templates, default arguments, out-of-line definitions, empty methods, and overloaded methods.

## Control Flow
Classes contain methods that either use no instance state or deliberately read/write fields and call non-static members. Diagnostics and fixes confirm when `static` is inserted and when methods remain non-static.

## Dependencies
The file depends on LLVM's lit substitutions and the clang-tidy test harness, primarily `%check_clang_tidy` or a direct `clang-tidy` invocation from its `RUN` lines. It also depends on Clang parsing the local C/C++ fixture declarations in this file.

## Integration Points
This source is integrated as a clang-tools-extra lit regression test for `readability-convert-member-functions-to-static`. It is not production library code; its API is the expected diagnostics and fix-it output consumed by FileCheck through `CHECK-MESSAGES`, `CHECK-FIXES`, `CHECK-NOTES`, and related suffixes. Changes to the corresponding clang-tidy checker should update this file when matcher behavior, diagnostic wording, or replacement text intentionally changes.

## Risks
Changing a member function to static affects overload resolution, virtual/interface expectations, address-taking, and out-of-line declaration consistency. Empty functions and inherited calls are especially easy to overdiagnose.

## Test/Build Signals
Build/test success is a passing lit run of the declared command(s): `%check_clang_tidy %s readability-convert-member-functions-to-static %t`. This file contains 1 `RUN` command(s), 17 message checks, 13 fix checks, and 0 note checks. A useful failure signal is a mismatch in warning text, diagnostic line/column, or rewritten source after `%check_clang_tidy` applies fixes.
