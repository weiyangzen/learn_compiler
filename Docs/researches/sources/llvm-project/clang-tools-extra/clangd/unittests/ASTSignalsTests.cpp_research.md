# Research: sources/llvm-project/clang-tools-extra/clangd/unittests/ASTSignalsTests.cpp

## Purpose
`ASTSignalsTests.cpp` verifies extraction of lightweight semantic signals from a parsed AST, especially namespace relevance, referenced symbol counts, and preferred include directive.

## Important APIs/Data Structures
The test exercises `ASTSignals::derive(ParsedAST)`, `ASTSignals::RelatedNamespaces`, `ASTSignals::ReferencedSymbols`, and `ASTSignals::InsertionDirective`. It uses `TestTU` to build an in-memory source/header pair and `TestIndex` helpers such as `ns()`, `cls()`, `var()`, `func()`, and `sym()` to construct expected `SymbolID`s.

## Control Flow
The single `TEST(ASTSignals, Derive)` builds a TU containing namespace nesting, anonymous namespace use, macro expansion, field access, namespace-qualified references, and unused symbols in a header. It derives AST signals, copies namespace and symbol maps into vectors, and checks them with gMock matchers.

## Dependencies
The test depends on `ASTSignals.h`, `TestIndex.h`, `TestTU.h`, LLVM `StringRef`, gMock, and gTest. It also indirectly depends on clangd AST building, symbol ID generation, and include-directive inference.

## Integration Points
The test validates behavior consumed by clangd features that rank or adapt results using AST-local context. It confirms that signal extraction sees referenced declarations across main-file code, headers, macros, namespaces, fields, and standard clangd symbol IDs.

## Risks
Expected counts are sensitive to AST traversal and symbol-ID construction details. Changes in macro/reference collection, anonymous namespace handling, or namespace symbol modeling may require coordinated expectation updates. The test intentionally excludes unused symbols, so regressions in filtering would be visible.

## Test/Build Signals
The file is part of the `ClangdTests` unittest target. Passing signal is the `ASTSignals.Derive` gTest succeeding with expected namespace counts, referenced symbol counts, and `Symbol::IncludeDirective::Include`.
