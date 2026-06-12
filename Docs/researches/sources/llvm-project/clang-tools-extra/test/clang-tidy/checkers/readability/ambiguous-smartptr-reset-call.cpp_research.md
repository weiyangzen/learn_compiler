# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/readability/ambiguous-smartptr-reset-call.cpp

## Purpose
This test exercises `readability-ambiguous-smartptr-reset-call`, which detects visually ambiguous `reset()` calls on smart pointers and on their pointees when both levels expose a zero-argument reset-like operation. It covers `std::unique_ptr`, `std::shared_ptr`, nested smart pointers, templates, member fields, accessors, and negative cases where arguments or non-resettable pointees make the call unambiguous.

## Important APIs/Data Structures
`std::unique_ptr`, `std::shared_ptr`, `operator->`, explicit dereference expressions, and custom `non_default_reset_ptr` form the relevant data model. Fixture classes `Resettable`, `ResettableWithParam`, `ResettableWithDefaultParams`, and `NonResettable` separate valid warning targets from safe calls.

## Control Flow
The file declares smart-pointer-like and pointee types, runs positive call patterns in functions, repeats them through template instantiation, then validates member and accessor contexts. `CHECK-MESSAGES` verifies warnings and explanatory notes, while `CHECK-FIXES` verifies rewrites to `= nullptr` or `(*ptr).reset()`.

## Dependencies
The file depends on LLVM's lit substitutions and the clang-tidy test harness, primarily `%check_clang_tidy` or a direct `clang-tidy` invocation from its `RUN` lines. It also depends on Clang parsing the local C/C++ fixture declarations in this file and the headers included by the fixture.

## Integration Points
This source is integrated as a clang-tools-extra lit regression test for `readability-ambiguous-smartptr-reset-call`. It is not production library code; its API is the expected diagnostics and fix-it output consumed by FileCheck through `CHECK-MESSAGES`, `CHECK-FIXES`, `CHECK-NOTES`, and related suffixes. Changes to the corresponding clang-tidy checker should update this file when matcher behavior, diagnostic wording, or replacement text intentionally changes.

## Risks
The risky area is expression spelling: nested dereferences, accessors, templates, and default parameters can change whether a replacement still names the intended object. False positives would make ordinary `reset(nullptr)` or pointee methods with required arguments noisy.

## Test/Build Signals
Build/test success is a passing lit run of the declared command(s): `%check_clang_tidy %s readability-ambiguous-smartptr-reset-call %t --fix-notes`. This file contains 1 `RUN` command(s), 96 message checks, 48 fix checks, and 0 note checks. A useful failure signal is a mismatch in warning text, diagnostic line/column, or rewritten source after `%check_clang_tidy` applies fixes.
