# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/readability/bitint-no-crash.c

## Purpose
This C23 regression test ensures `readability-magic-numbers` does not crash when parsing `_BitInt`-related syntax.

## Important APIs/Data Structures
The relevant language surface is C23 `_BitInt` and numeric literal handling under the magic-numbers matcher.

## Control Flow
The single `RUN` line invokes clang-tidy in C23-or-later mode. The absence of `CHECK-MESSAGES` is intentional: successful parsing and no crash are the expected signal.

## Dependencies
The file depends on LLVM's lit substitutions and the clang-tidy test harness, primarily `%check_clang_tidy` or a direct `clang-tidy` invocation from its `RUN` lines. It also depends on Clang parsing the local C/C++ fixture declarations in this file. Relevant command/configuration fragments include: `RUN: %check_clang_tidy -std=c23-or-later %s readability-magic-numbers %t`

## Integration Points
This source is integrated as a clang-tools-extra lit regression test for `readability-bitint`. It is not production library code; its API is the expected diagnostics and fix-it output consumed by FileCheck through `CHECK-MESSAGES`, `CHECK-FIXES`, `CHECK-NOTES`, and related suffixes. Changes to the corresponding clang-tidy checker should update this file when matcher behavior, diagnostic wording, or replacement text intentionally changes.

## Risks
New integer types can expose assumptions in literal width, signedness, or builtin type handling. This test is small, so it mainly catches crashes rather than semantic diagnostic regressions.

## Test/Build Signals
Build/test success is a passing lit run of the declared command(s): `%check_clang_tidy -std=c23-or-later %s readability-magic-numbers %t`. This file contains 1 `RUN` command(s), 0 message checks, 0 fix checks, and 0 note checks. A useful failure signal is a mismatch in warning text, diagnostic line/column, or rewritten source after `%check_clang_tidy` applies fixes.
