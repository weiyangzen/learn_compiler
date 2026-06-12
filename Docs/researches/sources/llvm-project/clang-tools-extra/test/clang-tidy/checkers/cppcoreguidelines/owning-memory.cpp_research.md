# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/cppcoreguidelines/owning-memory.cpp

## Purpose
This source file exercises the broad owning-memory checker contract. It belongs to the `cppcoreguidelines` clang-tidy test area and focuses on `gsl::owner` pointer aliases, new/delete, malloc/free, functions, fields, returns, parameters, and conversions. The primary checker exercised is `cppcoreguidelines-owning-memory`.

## Important APIs/Data Structures
Representative declarations/types: `T`, `unique_ptr`, `ArbitraryClass`, `ClassWithOwner`, `should`, `DefaultedDestructor`, `DeletedDestructor`, `HeapArray`, `TemplateValue`, `A`, `B`, `S`. These constructs are the API surface the checker observes through Clang AST and preprocessor callbacks.

## Control Flow
The lit control flow is driven by 1 `RUN:` command(s). They invoke `%check_clang_tidy` or `clang-tidy`, feed this file to the named checker, and then use FileCheck prefixes to validate diagnostics and optional rewrites. Within the source, the test arranges positive and negative examples around `cppcoreguidelines-owning-memory` and anchors expected behavior with 47 diagnostic/note check marker(s) and 0 fix-it check marker(s).

## Dependencies
The test depends on LLVM FileCheck prefixes embedded in comments. It also relies on the `cppcoreguidelines-owning-memory` checker implementation being registered in clang-tidy.

## Integration Points
This file integrates with LLVM's clang-tools-extra test suite through the `cppcoreguidelines-owning-memory` check name and the `%check_clang_tidy` wrapper. The visible FileCheck prefixes are `CHECK-NOTES`, which connect comments in this file to expected stderr diagnostics, notes, and rewritten output. Checker options in the command line exercise configurable behavior, especially none. As a regression test, its declarations are not library code; they are fixtures for AST, preprocessor, and fix-it integration.

## Risks
Key risks are templates and delayed parsing may hide or duplicate diagnostics. Changes to the checker should preserve both positive diagnostics and intentional non-diagnostics in this fixture.

## Test/Build Signals
The file has 505 lines. It declares 47 diagnostic/note FileCheck marker(s), 0 fix-it marker(s), and these check prefixes: `CHECK-NOTES`. Primary lit command signal: `%check_clang_tidy %s cppcoreguidelines-owning-memory %t`. A passing test means clang-tidy emits the expected diagnostics and, where applicable, produces the exact checked rewrites for this source.
