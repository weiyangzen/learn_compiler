# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/cppcoreguidelines/owning-memory-legacy-functions.cpp

## Purpose
This source file covers legacy producer/consumer configuration for owning-memory. It belongs to the `cppcoreguidelines` clang-tidy test area and focuses on malloc-family and FILE-like producers/consumers, `gsl::owner`, assignments, returns, deletes, and casts. The primary checker exercised is `cppcoreguidelines-owning-memory`.

## Important APIs/Data Structures
Representative declarations/types: `T`, `free`, `fclose`, `nonOwningCall`, `consumesResource`, `testNonCasted`, `testNonCastedOwner`, `test_resource_creators`, `test_legacy_consumers`. Configuration keys visible in the file: `cppcoreguidelines-owning-memory.LegacyResourceProducers`, `cppcoreguidelines-owning-memory.LegacyResourceConsumers`, `CheckOptions`. These constructs are the API surface the checker observes through Clang AST and preprocessor callbacks.

## Control Flow
The lit control flow is driven by 1 `RUN:` command(s). They invoke `%check_clang_tidy` or `clang-tidy`, feed this file to the named checker, and then use FileCheck prefixes to validate diagnostics and optional rewrites. Within the source, the test arranges positive and negative examples around `cppcoreguidelines-owning-memory` and anchors expected behavior with 38 diagnostic/note check marker(s) and 0 fix-it check marker(s).

## Dependencies
The test depends on LLVM FileCheck prefixes embedded in comments. It also relies on the `cppcoreguidelines-owning-memory` checker implementation being registered in clang-tidy.

## Integration Points
This file integrates with LLVM's clang-tools-extra test suite through the `cppcoreguidelines-owning-memory` check name and the `%check_clang_tidy` wrapper. The visible FileCheck prefixes are `CHECK-MESSAGES`, which connect comments in this file to expected stderr diagnostics, notes, and rewritten output. Checker options in the command line exercise configurable behavior, especially `cppcoreguidelines-owning-memory.LegacyResourceProducers`, `cppcoreguidelines-owning-memory.LegacyResourceConsumers`, `CheckOptions`. As a regression test, its declarations are not library code; they are fixtures for AST, preprocessor, and fix-it integration.

## Risks
Key risks are templates and delayed parsing may hide or duplicate diagnostics. Changes to the checker should preserve both positive diagnostics and intentional non-diagnostics in this fixture.

## Test/Build Signals
The file has 194 lines. It declares 38 diagnostic/note FileCheck marker(s), 0 fix-it marker(s), and these check prefixes: `CHECK-MESSAGES`. Primary lit command signal: `%check_clang_tidy %s cppcoreguidelines-owning-memory %t \ -config='{CheckOptions: \  {cppcoreguidelines-owning-memory.LegacyResourceProducers: "::malloc;::aligned_alloc;::realloc;::calloc;::fopen;::freopen;::tmpfile", \   cppcoreguidelines-owning-memory.LegacyResourceConsumers: "::free;::realloc;::freopen;::fclose"}}' \ -- -nostdlib -nostdinc++`. A passing test means clang-tidy emits the expected diagnostics and, where applicable, produces the exact checked rewrites for this source.
