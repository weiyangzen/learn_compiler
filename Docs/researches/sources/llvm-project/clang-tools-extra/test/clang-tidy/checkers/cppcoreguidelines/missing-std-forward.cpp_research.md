# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/cppcoreguidelines/missing-std-forward.cpp

## Purpose
This source file exercises the main missing-std-forward checker matrix. It belongs to the `cppcoreguidelines` clang-tidy test area and focuses on forwarding references, constructors, templates, lambdas, overloads, and false-positive suppressions. The primary checker exercised is `cppcoreguidelines-missing-std-forward`.

## Important APIs/Data Structures
Includes used by the fixture: `#include <utility>`. Representative declarations/types: `S`, `T`, `AClass`, `U`, `consumes_all`, `does_not_forward`, `does_not_forward_invoked`, `forwards_pairwise`, `does_not_forward_pack`, `mixed_params`, `does_not_forward_in_evaluated_code`, `lambda_value_capture`. These constructs are the API surface the checker observes through Clang AST and preprocessor callbacks.

## Control Flow
The lit control flow is driven by 1 `RUN:` command(s). They invoke `%check_clang_tidy` or `clang-tidy`, feed this file to the named checker, and then use FileCheck prefixes to validate diagnostics and optional rewrites. Within the source, the test arranges positive and negative examples around `cppcoreguidelines-missing-std-forward` and anchors expected behavior with 13 diagnostic/note check marker(s) and 0 fix-it check marker(s).

## Dependencies
The test depends on source/header includes (`#include <utility>`), LLVM FileCheck prefixes embedded in comments. It also relies on the `cppcoreguidelines-missing-std-forward` checker implementation being registered in clang-tidy.

## Integration Points
This file integrates with LLVM's clang-tools-extra test suite through the `cppcoreguidelines-missing-std-forward` check name and the `%check_clang_tidy` wrapper. The visible FileCheck prefixes are `CHECK-MESSAGES`, which connect comments in this file to expected stderr diagnostics, notes, and rewritten output. Checker options in the command line exercise configurable behavior, especially none. As a regression test, its declarations are not library code; they are fixtures for AST, preprocessor, and fix-it integration.

## Risks
Key risks are templates and delayed parsing may hide or duplicate diagnostics. Changes to the checker should preserve both positive diagnostics and intentional non-diagnostics in this fixture.

## Test/Build Signals
The file has 221 lines. It declares 13 diagnostic/note FileCheck marker(s), 0 fix-it marker(s), and these check prefixes: `CHECK-MESSAGES`. Primary lit command signal: `%check_clang_tidy %s cppcoreguidelines-missing-std-forward %t -- -- -fno-delayed-template-parsing`. A passing test means clang-tidy emits the expected diagnostics and, where applicable, produces the exact checked rewrites for this source.
