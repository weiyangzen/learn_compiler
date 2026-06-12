# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/cppcoreguidelines/missing-std-forward-custom-function.cpp

## Purpose
This source file verifies configurable forwarding-function recognition. It belongs to the `cppcoreguidelines` clang-tidy test area and focuses on forwarding references passed onward without the configured `custom_forward` call. The primary checker exercised is `cppcoreguidelines-missing-std-forward`.

## Important APIs/Data Structures
Includes used by the fixture: `#include <utility>`. Representative declarations/types: `T`, `decltype`, `forward_with_std`, `move_with_custom`. Configuration keys visible in the file: `cppcoreguidelines-missing-std-forward.ForwardFunction`, `CheckOptions`. These constructs are the API surface the checker observes through Clang AST and preprocessor callbacks.

## Control Flow
The lit control flow is driven by 1 `RUN:` command(s). They invoke `%check_clang_tidy` or `clang-tidy`, feed this file to the named checker, and then use FileCheck prefixes to validate diagnostics and optional rewrites. The command matrix includes language mode(s): `c++14-or-later`. Within the source, the test arranges positive and negative examples around `cppcoreguidelines-missing-std-forward` and anchors expected behavior with 1 diagnostic/note check marker(s) and 0 fix-it check marker(s).

## Dependencies
The test depends on source/header includes (`#include <utility>`), LLVM FileCheck prefixes embedded in comments. It also relies on the `cppcoreguidelines-missing-std-forward` checker implementation being registered in clang-tidy.

## Integration Points
This file integrates with LLVM's clang-tools-extra test suite through the `cppcoreguidelines-missing-std-forward` check name and the `%check_clang_tidy` wrapper. The visible FileCheck prefixes are `CHECK-MESSAGES`, which connect comments in this file to expected stderr diagnostics, notes, and rewritten output. Checker options in the command line exercise configurable behavior, especially `cppcoreguidelines-missing-std-forward.ForwardFunction`, `CheckOptions`. As a regression test, its declarations are not library code; they are fixtures for AST, preprocessor, and fix-it integration.

## Risks
Key risks are language-standard differences can affect AST shape and available syntax; templates and delayed parsing may hide or duplicate diagnostics. Changes to the checker should preserve both positive diagnostics and intentional non-diagnostics in this fixture.

## Test/Build Signals
The file has 28 lines. It declares 1 diagnostic/note FileCheck marker(s), 0 fix-it marker(s), and these check prefixes: `CHECK-MESSAGES`. Primary lit command signal: `%check_clang_tidy -std=c++14-or-later %s cppcoreguidelines-missing-std-forward %t -- \ -config="{CheckOptions: {cppcoreguidelines-missing-std-forward.ForwardFunction: custom_forward}}" -- -fno-delayed-template-parsing`. A passing test means clang-tidy emits the expected diagnostics and, where applicable, produces the exact checked rewrites for this source.
