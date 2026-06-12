# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/google/objc-global-variable-declaration.mm

## Purpose
This source file tests Objective-C global variable naming/fix-it style. It belongs to the `google` clang-tidy test area and focuses on NSString globals, static const pointers, Objective-C literals, and class static members. The primary checker exercised is `google-objc-global-variable-declaration`.

## Important APIs/Data Structures
Representative declarations/types: `NSString`, `MyTest`. These constructs are the API surface the checker observes through Clang AST and preprocessor callbacks.

## Control Flow
The lit control flow is driven by 1 `RUN:` command(s). They invoke `%check_clang_tidy` or `clang-tidy`, feed this file to the named checker, and then use FileCheck prefixes to validate diagnostics and optional rewrites. Within the source, the test arranges positive and negative examples around `google-objc-global-variable-declaration` and anchors expected behavior with 1 diagnostic/note check marker(s) and 1 fix-it check marker(s).

## Dependencies
The test depends on LLVM FileCheck prefixes embedded in comments. It also relies on the `google-objc-global-variable-declaration` checker implementation being registered in clang-tidy.

## Integration Points
This file integrates with LLVM's clang-tools-extra test suite through the `google-objc-global-variable-declaration` check name and the `%check_clang_tidy` wrapper. The visible FileCheck prefixes are `CHECK-FIXES`, `CHECK-MESSAGES`, which connect comments in this file to expected stderr diagnostics, notes, and rewritten output. Checker options in the command line exercise configurable behavior, especially none. As a regression test, its declarations are not library code; they are fixtures for AST, preprocessor, and fix-it integration.

## Risks
Key risks are fix-it checks are sensitive to formatting, initializer ordering, and include insertion; Objective-C++ parsing and platform-specific declarations must remain available. Changes to the checker should preserve both positive diagnostics and intentional non-diagnostics in this fixture.

## Test/Build Signals
The file has 10 lines. It declares 1 diagnostic/note FileCheck marker(s), 1 fix-it marker(s), and these check prefixes: `CHECK-FIXES`, `CHECK-MESSAGES`. Primary lit command signal: `%check_clang_tidy %s google-objc-global-variable-declaration %t`. A passing test means clang-tidy emits the expected diagnostics and, where applicable, produces the exact checked rewrites for this source.
