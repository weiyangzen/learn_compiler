# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/readability/identifier-naming-bugfix.cpp

## Purpose
This regression test uses `-expect-clang-tidy-error` to document a known or intentional error path in `readability-identifier-naming` around structured bindings and member contexts.

## Important APIs/Data Structures
The source includes a structured binding-like declaration and a simple `Foo::foo` member context.

## Control Flow
The harness expects clang-tidy to report an error rather than treating the run as an ordinary clean test. The source is intentionally minimal to isolate the bugfix scenario.

## Dependencies
The file depends on LLVM's lit substitutions and the clang-tidy test harness, primarily `%check_clang_tidy` or a direct `clang-tidy` invocation from its `RUN` lines. It also depends on Clang parsing the local C/C++ fixture declarations in this file.

## Integration Points
This source is integrated as a clang-tools-extra lit regression test for `readability-identifier-naming`. It is not production library code; its API is the expected diagnostics and fix-it output consumed by FileCheck through `CHECK-MESSAGES`, `CHECK-FIXES`, `CHECK-NOTES`, and related suffixes. Changes to the corresponding clang-tidy checker should update this file when matcher behavior, diagnostic wording, or replacement text intentionally changes.

## Risks
Because the test asserts error behavior, future changes may need to update it when the underlying limitation is fixed. It should remain narrow to avoid hiding unrelated naming regressions.

## Test/Build Signals
Build/test success is a passing lit run of the declared command(s): `%check_clang_tidy -expect-clang-tidy-error %s readability-identifier-naming %t`. This file contains 1 `RUN` command(s), 1 message checks, 0 fix checks, and 0 note checks. A useful failure signal is a mismatch in warning text, diagnostic line/column, or rewritten source after `%check_clang_tidy` applies fixes.
