# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/fuchsia/overloaded-operator.cpp

## Purpose
This source file checks Fuchsia overloaded-operator restrictions. It belongs to the `fuchsia` clang-tidy test area and focuses on member and non-member overloaded operators with allowed assignment/call/index exceptions. The primary checker exercised is `fuchsia-overloaded-operator`.

## Important APIs/Data Structures
Representative declarations/types: `A`, `B`. These constructs are the API surface the checker observes through Clang AST and preprocessor callbacks.

## Control Flow
The lit control flow is driven by 1 `RUN:` command(s). They invoke `%check_clang_tidy` or `clang-tidy`, feed this file to the named checker, and then use FileCheck prefixes to validate diagnostics and optional rewrites. Within the source, the test arranges positive and negative examples around `fuchsia-overloaded-operator` and anchors expected behavior with 5 diagnostic/note check marker(s) and 0 fix-it check marker(s).

## Dependencies
The test depends on LLVM FileCheck prefixes embedded in comments. It also relies on the `fuchsia-overloaded-operator` checker implementation being registered in clang-tidy.

## Integration Points
This file integrates with LLVM's clang-tools-extra test suite through the `fuchsia-overloaded-operator` check name and the `%check_clang_tidy` wrapper. The visible FileCheck prefixes are `CHECK-MESSAGES`, `CHECK-MESSAGES-NOT`, which connect comments in this file to expected stderr diagnostics, notes, and rewritten output. Checker options in the command line exercise configurable behavior, especially none. As a regression test, its declarations are not library code; they are fixtures for AST, preprocessor, and fix-it integration.

## Risks
Key risks are negative checks protect against false positives and are easy to break with broader matchers. Changes to the checker should preserve both positive diagnostics and intentional non-diagnostics in this fixture.

## Test/Build Signals
The file has 23 lines. It declares 5 diagnostic/note FileCheck marker(s), 0 fix-it marker(s), and these check prefixes: `CHECK-MESSAGES`, `CHECK-MESSAGES-NOT`. Primary lit command signal: `%check_clang_tidy %s fuchsia-overloaded-operator %t`. A passing test means clang-tidy emits the expected diagnostics and, where applicable, produces the exact checked rewrites for this source.
