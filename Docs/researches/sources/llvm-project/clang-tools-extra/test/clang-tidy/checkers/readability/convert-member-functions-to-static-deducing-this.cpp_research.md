# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/readability/convert-member-functions-to-static-deducing-this.cpp

## Purpose
This C++23 test verifies `readability-convert-member-functions-to-static` for explicit-object-parameter member functions using deducing `this` syntax.

## Important APIs/Data Structures
Fixtures include `this Hello self`, lvalue/rvalue/self forwarding references, unnamed explicit object parameters, overloads, lambdas, base classes, and access to `self.str_`.

## Control Flow
The check identifies explicit-object member functions that do not need instance dispatch and validates static conversions where safe. Negative cases keep functions that depend on object state or overload behavior.

## Dependencies
The file depends on LLVM's lit substitutions and the clang-tidy test harness, primarily `%check_clang_tidy` or a direct `clang-tidy` invocation from its `RUN` lines. It also depends on Clang parsing the local C/C++ fixture declarations in this file and the headers included by the fixture. Relevant command/configuration fragments include: `RUN: %check_clang_tidy -std=c++23-or-later %s readability-convert-member-functions-to-static %t`

## Integration Points
This source is integrated as a clang-tools-extra lit regression test for `readability-convert-member-functions-to-static`. It is not production library code; its API is the expected diagnostics and fix-it output consumed by FileCheck through `CHECK-MESSAGES`, `CHECK-FIXES`, `CHECK-NOTES`, and related suffixes. Changes to the corresponding clang-tidy checker should update this file when matcher behavior, diagnostic wording, or replacement text intentionally changes.

## Risks
Deducing `this` changes how object access is expressed. The check must not erase semantics around reference category, forwarding self, overload sets, or inherited methods.

## Test/Build Signals
Build/test success is a passing lit run of the declared command(s): `%check_clang_tidy -std=c++23-or-later %s readability-convert-member-functions-to-static %t`. This file contains 1 `RUN` command(s), 6 message checks, 6 fix checks, and 0 note checks. A useful failure signal is a mismatch in warning text, diagnostic line/column, or rewritten source after `%check_clang_tidy` applies fixes.
