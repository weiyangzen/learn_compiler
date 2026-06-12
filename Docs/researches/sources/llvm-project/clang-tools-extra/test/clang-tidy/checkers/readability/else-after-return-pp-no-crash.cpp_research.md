# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/readability/else-after-return-pp-no-crash.cpp

## Purpose
This regression test ensures `readability-else-after-return` does not crash when preprocessor directives interact with an `else`-after-return pattern.

## Important APIs/Data Structures
The surface is ordinary function control flow interleaved with preprocessor directives.

## Control Flow
The direct `clang-tidy` invocation has no FileCheck expectations; successful completion is the test signal.

## Dependencies
The file depends on LLVM's lit substitutions and the clang-tidy test harness, primarily `%check_clang_tidy` or a direct `clang-tidy` invocation from its `RUN` lines. It also depends on Clang parsing the local C/C++ fixture declarations in this file.

## Integration Points
This source is integrated as a clang-tools-extra lit regression test for `readability-else-after-return`. It is not production library code; its API is the expected diagnostics and fix-it output consumed by FileCheck through `CHECK-MESSAGES`, `CHECK-FIXES`, `CHECK-NOTES`, and related suffixes. Changes to the corresponding clang-tidy checker should update this file when matcher behavior, diagnostic wording, or replacement text intentionally changes.

## Risks
Preprocessor-conditioned source ranges can be discontinuous. A refactoring check that assumes contiguous tokens may crash or build invalid replacements.

## Test/Build Signals
Build/test success is a passing lit run of the declared command(s): `clang-tidy %s -checks=-*,readability-else-after-return --`. This file contains 1 `RUN` command(s), 0 message checks, 0 fix checks, and 0 note checks. A useful failure signal is a mismatch in warning text, diagnostic line/column, or rewritten source after `%check_clang_tidy` applies fixes.
