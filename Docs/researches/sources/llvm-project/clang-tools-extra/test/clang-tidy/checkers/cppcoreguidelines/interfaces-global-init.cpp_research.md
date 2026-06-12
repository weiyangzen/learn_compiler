# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/cppcoreguidelines/interfaces-global-init.cpp

## Purpose
This source file checks rejection of non-constant global initialization. It belongs to the `cppcoreguidelines` clang-tidy test area and focuses on constexpr-safe globals, extern declarations, pointer/reference global initializers, and function-call initializers. The primary checker exercised is `cppcoreguidelines-interfaces-global-init`.

## Important APIs/Data Structures
Representative declarations/types: `A`, `B`, `B1`, `D`, `Enum`, `B2`, `makesInt`, `takesInt`, `takesIntPtr`, `f`, `Fingerprint`. These constructs are the API surface the checker observes through Clang AST and preprocessor callbacks.

## Control Flow
The lit control flow is driven by 1 `RUN:` command(s). They invoke `%check_clang_tidy` or `clang-tidy`, feed this file to the named checker, and then use FileCheck prefixes to validate diagnostics and optional rewrites. Within the source, the test arranges positive and negative examples around `cppcoreguidelines-interfaces-global-init` and anchors expected behavior with 8 diagnostic/note check marker(s) and 0 fix-it check marker(s).

## Dependencies
The test depends on LLVM FileCheck prefixes embedded in comments. It also relies on the `cppcoreguidelines-interfaces-global-init` checker implementation being registered in clang-tidy.

## Integration Points
This file integrates with LLVM's clang-tools-extra test suite through the `cppcoreguidelines-interfaces-global-init` check name and the `%check_clang_tidy` wrapper. The visible FileCheck prefixes are `CHECK-MESSAGES`, which connect comments in this file to expected stderr diagnostics, notes, and rewritten output. Checker options in the command line exercise configurable behavior, especially none. As a regression test, its declarations are not library code; they are fixtures for AST, preprocessor, and fix-it integration.

## Risks
Key risks are diagnostic text and source ranges must remain aligned with the checker implementation. Changes to the checker should preserve both positive diagnostics and intentional non-diagnostics in this fixture.

## Test/Build Signals
The file has 116 lines. It declares 8 diagnostic/note FileCheck marker(s), 0 fix-it marker(s), and these check prefixes: `CHECK-MESSAGES`. Primary lit command signal: `%check_clang_tidy %s cppcoreguidelines-interfaces-global-init %t`. A passing test means clang-tidy emits the expected diagnostics and, where applicable, produces the exact checked rewrites for this source.
