# Research: sources/llvm-project/clang-tools-extra/include-cleaner/unittests/AnalysisTest.cpp

## Purpose
This file is an end-to-end unit test for include-cleaner analysis. It verifies how `walkUsed`, `analyze`, `fixIncludes`, and hint ordering connect AST references, macro references, pragma metadata, standard-library mappings, and include edits.

## Important APIs/data structures
The main fixtures are `WalkUsedTest` and `AnalyzeTest`, both built around `clang::Testing::TestAST`, `TestInputs`, `PragmaIncludes`, and, for analysis, `RecordedPP`. `offsetToProviders()` drives `walkUsed()` over top-level main-file declarations and returns a multimap from annotated offsets to provider `Header` vectors. The tests exercise `SymbolReference`, `Header`, `AnalysisResults`, `Include`, `Includes`, `Hints`, and `Hinted<T>`.

## Control flow
`WalkUsedTest` installs a `SyntaxOnlyAction` hook that records IWYU pragmas before parsing. Individual tests populate in-memory headers, build a `TestAST`, collect main-file declarations, and assert that each annotated source use maps to expected providers. `AnalyzeTest` records both preprocessor events and pragmas, optionally overlays an in-memory VFS, then calls `analyze()` and inspects missing and unused include results. The tail tests validate macro-location filtering, template redeclaration provider selection, identity macro behavior, token-concat macros, and `fixIncludes()` insertion/removal formatting.

## Dependencies
The file depends on include-cleaner public headers (`Analysis.h`, `Record.h`, `Types.h`) plus internal headers (`AnalysisInternal.h`, `TypesInternal.h`). It uses Clang AST, preprocessor, file/source managers, formatting, `TestAST`, standard-library header mapping, LLVM annotations, VFS, and gtest/gmock matchers.

## Integration points
These tests are registered through the include-cleaner unit-test CMake target. They validate integration between recorded preprocessing state, pragma include records, AST walking, header provider lookup, standard-library symbol lookup, include spelling/fixing, and virtual-file-system path handling.

## Risks
The tests encode subtle source-location expectations, especially for macro IDs with distinct expansion and spelling locations. Provider ranking can be sensitive to canonical declarations, template specialization selection, symlink spelling, and standard-library mapping changes. Some expectations are marked FIXME, including identity macro attribution and template/source-location limitations.

## Test/build signals
The file is built into `ClangIncludeCleanerTests`. Passing tests signal that include-cleaner can detect missing transitive includes, unused direct includes, private-to-public IWYU mappings, resource-directory exclusions, macro uses, implicit operator new/delete handling, and include edits under LLVM formatting.
