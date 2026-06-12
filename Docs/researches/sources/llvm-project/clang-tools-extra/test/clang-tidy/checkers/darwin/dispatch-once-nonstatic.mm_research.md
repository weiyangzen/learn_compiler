# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/darwin/dispatch-once-nonstatic.mm

## Purpose
This source file checks that `dispatch_once` predicates are static/global. It belongs to the `darwin` clang-tidy test area and focuses on Objective-C blocks, dispatch_once_t globals, locals, parameters, fields, and fix-it insertion of `static`. The primary checker exercised is `darwin-dispatch-once-nonstatic`.

## Important APIs/Data Structures
Representative declarations/types: `OnceStruct`, `dispatch_once`, `bad_dispatch_once`, `Correct`, `Incorrect`. These constructs are the API surface the checker observes through Clang AST and preprocessor callbacks.

## Control Flow
The lit control flow is driven by 1 `RUN:` command(s). They invoke `%check_clang_tidy` or `clang-tidy`, feed this file to the named checker, and then use FileCheck prefixes to validate diagnostics and optional rewrites. Within the source, the test arranges positive and negative examples around `darwin-dispatch-once-nonstatic` and anchors expected behavior with 3 diagnostic/note check marker(s) and 2 fix-it check marker(s).

## Dependencies
The test depends on LLVM FileCheck prefixes embedded in comments. It also relies on the `darwin-dispatch-once-nonstatic` checker implementation being registered in clang-tidy.

## Integration Points
This file integrates with LLVM's clang-tools-extra test suite through the `darwin-dispatch-once-nonstatic` check name and the `%check_clang_tidy` wrapper. The visible FileCheck prefixes are `CHECK-FIXES`, `CHECK-MESSAGES`, which connect comments in this file to expected stderr diagnostics, notes, and rewritten output. Checker options in the command line exercise configurable behavior, especially none. As a regression test, its declarations are not library code; they are fixtures for AST, preprocessor, and fix-it integration.

## Risks
Key risks are fix-it checks are sensitive to formatting, initializer ordering, and include insertion; Objective-C++ parsing and platform-specific declarations must remain available. Changes to the checker should preserve both positive diagnostics and intentional non-diagnostics in this fixture.

## Test/Build Signals
The file has 48 lines. It declares 3 diagnostic/note FileCheck marker(s), 2 fix-it marker(s), and these check prefixes: `CHECK-FIXES`, `CHECK-MESSAGES`. Primary lit command signal: `%check_clang_tidy %s darwin-dispatch-once-nonstatic %t`. A passing test means clang-tidy emits the expected diagnostics and, where applicable, produces the exact checked rewrites for this source.
