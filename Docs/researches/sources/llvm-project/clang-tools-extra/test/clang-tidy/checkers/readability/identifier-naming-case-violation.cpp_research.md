# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/readability/identifier-naming-case-violation.cpp

## Purpose
This direct `clang-tidy` test verifies that invalid case-style option values for `readability-identifier-naming` produce configuration diagnostics.

## Important APIs/Data Structures
The run config sets naming options such as `FunctionCase` to invalid or deprecated spellings.

## Control Flow
Rather than using `%check_clang_tidy`, the file runs clang-tidy and checks stderr/stdout for configuration warnings. There are no source-level fix checks.

## Dependencies
The file depends on LLVM's lit substitutions and the clang-tidy test harness, primarily `%check_clang_tidy` or a direct `clang-tidy` invocation from its `RUN` lines. It also depends on Clang parsing the local C/C++ fixture declarations in this file. Relevant command/configuration fragments include: `RUN:   -config="{CheckOptions: {\`

## Integration Points
This source is integrated as a clang-tools-extra lit regression test for `readability-identifier-naming`. It is not production library code; its API is the expected diagnostics and fix-it output consumed by FileCheck through `CHECK-MESSAGES`, `CHECK-FIXES`, `CHECK-NOTES`, and related suffixes. Changes to the corresponding clang-tidy checker should update this file when matcher behavior, diagnostic wording, or replacement text intentionally changes.

## Risks
Bad configuration should fail visibly and explain the accepted values. Silent fallback would make naming policy enforcement unpredictable.

## Test/Build Signals
Build/test success is a passing lit run of the declared command(s): `clang-tidy %s -checks=readability-identifier-naming \` `-config="{CheckOptions: {\` `readability-identifier-naming.FunctionCase: camelback, \`. This file contains 9 `RUN` command(s), 0 message checks, 0 fix checks, and 0 note checks. A useful failure signal is a mismatch in warning text, diagnostic line/column, or rewritten source after `%check_clang_tidy` applies fixes.
