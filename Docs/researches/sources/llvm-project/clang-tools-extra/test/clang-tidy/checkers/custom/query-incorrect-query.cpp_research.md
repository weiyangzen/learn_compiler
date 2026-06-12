# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/custom/query-incorrect-query.cpp

## Purpose
This source file tests diagnostics emitted from invalid custom query configuration. It belongs to the `custom` clang-tidy test area and focuses on a static variable target plus config-file errors from the custom query loader. The primary checker exercised is `query-incorrect-query`.

## Important APIs/Data Structures
The file is intentionally small and uses direct declarations/expressions as the test data structure. These constructs are the API surface the checker observes through Clang AST and preprocessor callbacks.

## Control Flow
The lit control flow is driven by 1 `RUN:` command(s). They invoke `%check_clang_tidy` or `clang-tidy`, feed this file to the named checker, and then use FileCheck prefixes to validate diagnostics and optional rewrites. Within the source, the test arranges positive and negative examples around `query-incorrect-query` and anchors expected behavior with 3 diagnostic/note check marker(s) and 0 fix-it check marker(s).

## Dependencies
The test depends on nearby `Inputs` fixtures, external clang-tidy YAML configuration, LLVM FileCheck prefixes embedded in comments. It also relies on the `query-incorrect-query` checker implementation being registered in clang-tidy.

## Integration Points
This file integrates with LLVM's clang-tools-extra test suite through the `query-incorrect-query` check name and the `%check_clang_tidy` wrapper. The visible FileCheck prefixes are `CHECK-MESSAGES`, which connect comments in this file to expected stderr diagnostics, notes, and rewritten output. Checker options in the command line exercise configurable behavior, especially none. As a regression test, its declarations are not library code; they are fixtures for AST, preprocessor, and fix-it integration.

## Risks
Key risks are diagnostic text and source ranges must remain aligned with the checker implementation. Changes to the checker should preserve both positive diagnostics and intentional non-diagnostics in this fixture.

## Test/Build Signals
The file has 8 lines. It declares 3 diagnostic/note FileCheck marker(s), 0 fix-it marker(s), and these check prefixes: `CHECK-MESSAGES`. Primary lit command signal: `%check_clang_tidy %s custom-* %t --config-file=%S/Inputs/incorrect-clang-tidy.yml`. A passing test means clang-tidy emits the expected diagnostics and, where applicable, produces the exact checked rewrites for this source.
