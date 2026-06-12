# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/cppcoreguidelines/no-malloc.cpp

## Purpose
This source file covers default C allocation API bans. It belongs to the `cppcoreguidelines` clang-tidy test area and focuses on malloc, calloc, realloc, free, alloca, casts, and ordinary non-matching functions. The primary checker exercised is `cppcoreguidelines-no-malloc`.

## Important APIs/Data Structures
Representative declarations/types: `free`, `malloced_array`, `newed_array`, `arbitrary_call`. These constructs are the API surface the checker observes through Clang AST and preprocessor callbacks.

## Control Flow
The lit control flow is driven by 1 `RUN:` command(s). They invoke `%check_clang_tidy` or `clang-tidy`, feed this file to the named checker, and then use FileCheck prefixes to validate diagnostics and optional rewrites. Within the source, the test arranges positive and negative examples around `cppcoreguidelines-no-malloc` and anchors expected behavior with 6 diagnostic/note check marker(s) and 0 fix-it check marker(s).

## Dependencies
The test depends on LLVM FileCheck prefixes embedded in comments. It also relies on the `cppcoreguidelines-no-malloc` checker implementation being registered in clang-tidy.

## Integration Points
This file integrates with LLVM's clang-tools-extra test suite through the `cppcoreguidelines-no-malloc` check name and the `%check_clang_tidy` wrapper. The visible FileCheck prefixes are `CHECK-MESSAGES`, which connect comments in this file to expected stderr diagnostics, notes, and rewritten output. Checker options in the command line exercise configurable behavior, especially none. As a regression test, its declarations are not library code; they are fixtures for AST, preprocessor, and fix-it integration.

## Risks
Key risks are diagnostic text and source ranges must remain aligned with the checker implementation. Changes to the checker should preserve both positive diagnostics and intentional non-diagnostics in this fixture.

## Test/Build Signals
The file has 42 lines. It declares 6 diagnostic/note FileCheck marker(s), 0 fix-it marker(s), and these check prefixes: `CHECK-MESSAGES`. Primary lit command signal: `%check_clang_tidy %s cppcoreguidelines-no-malloc %t`. A passing test means clang-tidy emits the expected diagnostics and, where applicable, produces the exact checked rewrites for this source.
