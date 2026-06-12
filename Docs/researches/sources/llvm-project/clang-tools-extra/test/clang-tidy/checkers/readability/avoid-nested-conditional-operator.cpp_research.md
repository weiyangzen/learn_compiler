# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/readability/avoid-nested-conditional-operator.cpp

## Purpose
This compact test verifies that `readability-avoid-nested-conditional-operator` reports nested ternary expressions in condition, true, and false arms, including heavily parenthesized cases.

## Important APIs/Data Structures
The only data structures are integer globals initialized with conditional expressions and a `CONDITIONAL_EXPR` macro. These are enough to drive AST matching for nested `ConditionalOperator` nodes.

## Control Flow
Each initializer presents a different nesting shape. The test expects warnings for direct nested conditionals and intentionally avoids macro-expanded diagnostics for the macro case.

## Dependencies
The file depends on LLVM's lit substitutions and the clang-tidy test harness, primarily `%check_clang_tidy` or a direct `clang-tidy` invocation from its `RUN` lines. It also depends on Clang parsing the local C/C++ fixture declarations in this file.

## Integration Points
This source is integrated as a clang-tools-extra lit regression test for `readability-avoid-nested-conditional-operator`. It is not production library code; its API is the expected diagnostics and fix-it output consumed by FileCheck through `CHECK-MESSAGES`, `CHECK-FIXES`, `CHECK-NOTES`, and related suffixes. Changes to the corresponding clang-tidy checker should update this file when matcher behavior, diagnostic wording, or replacement text intentionally changes.

## Risks
Nested ternaries are easy to find syntactically, but macro expansion and parentheses can cause duplicate or misleading diagnostics. The test protects against both missed parenthesized nests and unsafe macro reporting.

## Test/Build Signals
Build/test success is a passing lit run of the declared command(s): `%check_clang_tidy %s readability-avoid-nested-conditional-operator %t`. This file contains 1 `RUN` command(s), 10 message checks, 0 fix checks, and 0 note checks. A useful failure signal is a mismatch in warning text, diagnostic line/column, or rewritten source after `%check_clang_tidy` applies fixes.
