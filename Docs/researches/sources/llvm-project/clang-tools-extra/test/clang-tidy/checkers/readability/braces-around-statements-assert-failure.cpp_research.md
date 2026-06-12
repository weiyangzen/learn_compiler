# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/readability/braces-around-statements-assert-failure.cpp

## Purpose
This negative driver test checks that `readability-braces-around-statements` fails cleanly on malformed code instead of asserting internally.

## Important APIs/Data Structures
The fixtures are intentionally incomplete function bodies that stress parser recovery around statement bodies.

## Control Flow
The `RUN` line uses `not clang-tidy`, expecting the tool invocation to fail due to source errors. There are no fix checks because the behavior under test is graceful failure, not a rewrite.

## Dependencies
The file depends on LLVM's lit substitutions and the clang-tidy test harness, primarily `%check_clang_tidy` or a direct `clang-tidy` invocation from its `RUN` lines. It also depends on Clang parsing the local C/C++ fixture declarations in this file.

## Integration Points
This source is integrated as a clang-tools-extra lit regression test for `readability-braces-around-statements`. It is not production library code; its API is the expected diagnostics and fix-it output consumed by FileCheck through `CHECK-MESSAGES`, `CHECK-FIXES`, `CHECK-NOTES`, and related suffixes. Changes to the corresponding clang-tidy checker should update this file when matcher behavior, diagnostic wording, or replacement text intentionally changes.

## Risks
Malformed inputs can leave AST nodes without the locations the check expects. The regression value is preventing an assertion or crash from replacing a normal clang diagnostic.

## Test/Build Signals
Build/test success is a passing lit run of the declared command(s): `not clang-tidy -checks='-*,readability-braces-around-statements' %s --`. This file contains 1 `RUN` command(s), 0 message checks, 0 fix checks, and 0 note checks. A useful failure signal is a mismatch in warning text, diagnostic line/column, or rewritten source after `%check_clang_tidy` applies fixes.
