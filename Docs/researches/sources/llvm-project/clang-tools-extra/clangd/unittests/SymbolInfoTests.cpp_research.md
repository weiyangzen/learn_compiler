# Research: sources/llvm-project/clang-tools-extra/clangd/unittests/SymbolInfoTests.cpp

## Purpose
This file tests clangd's ability to derive `SymbolDetails` from declarations. It verifies that symbol kind, container name, declared name, and display name are correct for a broad set of C++ constructs.

## Important APIs/Data Structures
The central data structures are `SymbolDetails`, `index::SymbolKind`, and the local `ExpectedSymbolDetails` table. The test builds annotated C++ snippets with `Annotations`, parses them with `TestTU`, locates declarations near marks, and compares the actual details against the expected kind/container/name/display-name tuple.

## Control Flow
The single `SymbolInfoTests.All` test iterates over many annotated cases. For each case, it creates a test translation unit, builds an AST, asks the symbol-info implementation for details at the marked locations, and checks all expected fields.

## Dependencies
It depends on clangd AST and symbol-info functionality, `Annotations.h`, `TestTU.h`, clang indexing symbol kinds, and gtest/gmock. The file stays within the local clangd test harness rather than invoking the server.

## Integration Points
The tested symbol details feed clangd user features that need semantic identity or display text, such as symbol info requests, hover-like displays, and index/AST bridging. It also checks that clang declaration kinds are mapped into clangd's public symbol model consistently.

## Risks
The table is sensitive to AST classification changes, anonymous contexts, overloaded operators, templates, namespaces, local declarations, and display-name formatting. Small naming-policy changes can break exact expectations even when symbol lookup still works.

## Test/Build Signals
The primary signal is `SymbolInfoTests.All` passing in the clangd unit tests. Build failures point to changed symbol-info APIs; runtime failures point to mismatches in kind mapping, container qualification, or display-name formatting.
