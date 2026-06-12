# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/readability/duplicate-include.cpp

## Purpose
This is the main test for `readability-duplicate-include`, covering duplicate user headers, system headers, guarded headers, check-header behavior, and fix-it removal of repeated include directives.

## Important APIs/Data Structures
The surface is `#include` directives, `-I` and `-isystem` search paths, the `%check_clang_tidy -check-header` harness, and fixture headers under `Inputs/duplicate-include`.

## Control Flow
The test invokes clang-tidy with header checking, repeats includes in source and headers, and expects diagnostics/fixes for redundant includes while preserving first includes and special cases.

## Dependencies
The file depends on LLVM's lit substitutions and the clang-tidy test harness, primarily `%check_clang_tidy` or a direct `clang-tidy` invocation from its `RUN` lines. It also depends on Clang parsing the local C/C++ fixture declarations in this file and the headers included by the fixture.

## Integration Points
This source is integrated as a clang-tools-extra lit regression test for `readability-duplicate-include`. It is not production library code; its API is the expected diagnostics and fix-it output consumed by FileCheck through `CHECK-MESSAGES`, `CHECK-FIXES`, `CHECK-NOTES`, and related suffixes. Changes to the corresponding clang-tidy checker should update this file when matcher behavior, diagnostic wording, or replacement text intentionally changes.

## Risks
Include equivalence is path-sensitive. Removing a duplicate from the wrong file, mishandling system headers, or ignoring header-filter behavior can change preprocessing results.

## Test/Build Signals
Build/test success is a passing lit run of the declared command(s): `%check_clang_tidy -check-header %S/Inputs/duplicate-include/duplicate-include.h \` `%s readability-duplicate-include %t -- \` `-- -isystem %S/Inputs/duplicate-include/system -I %S/Inputs/duplicate-include`. This file contains 3 `RUN` command(s), 5 message checks, 24 fix checks, and 0 note checks. A useful failure signal is a mismatch in warning text, diagnostic line/column, or rewritten source after `%check_clang_tidy` applies fixes.
