# Research: sources/llvm-project/clang-tools-extra/clangd/unittests/HeaderSourceSwitchTests.cpp

## Purpose

This file tests clangd's ability to switch between corresponding header and source files. It covers filename-extension heuristics, C++ module interface extensions, AST/index-based symbol voting, server integration, local declaration filtering, and path case-sensitivity behavior.

## Important APIs/data structures

- `getCorrespondingHeaderOrSource()` is the primary API under test, called with either a filesystem view or an AST plus symbol index.
- `MockFS` provides in-memory files for heuristic extension matching.
- `TestTU` builds ASTs, header symbols, and indexes for source/header relationship tests.
- `SymbolSlab::Builder` and `MemIndex::build()` create an index with declarations and definitions used for symbol-based switching.
- `getIndexableLocalDecls()` extracts declarations from an AST that are useful for index-based correspondence scoring.
- `declNamed` is a custom matcher for expected local declaration qualified names.
- `ClangdServer`, `runAddDocument()`, and `runSwitchHeaderSource()` exercise the LSP-facing server path.

## Control flow

`FileHeuristic` creates paired source/header paths in `MockFS` and asks for the counterpart using only filename heuristics, checking common and uppercase extensions. `ModuleInterfaces` repeats that pattern for `.cppm`, `.ccm`, `.cxxm`, and `.c++m` module-interface files.

`GetLocalDecls` builds a TU with header and source code, then verifies that public, named, indexable declarations are returned while anonymous-namespace implementation details are excluded. `FromHeaderToSource` builds an index containing symbols declared in a header and defined in `a.cpp` or `b.cpp`; each header snippet is scored by indexed definitions, with ties broken by path order. `FromSourceToHeader` performs the inverse using includes and a `TestTU` index.

`ClangdServerIntegration` configures include search paths, enables the dynamic symbol index, adds a source document, and verifies that server-level header/source switching resolves a header that filename heuristics alone would miss. `CaseSensitivity` queries with a differently cased header path and asserts platform-dependent behavior using `CLANGD_PATH_CASE_INSENSITIVE`.

## Dependencies

The file includes `HeaderSourceSwitch.h`, `SyncAPI.h`, `TestFS.h`, `TestTU.h`, `index/MemIndex.h`, clangd path support, LLVM testing support helpers, gtest/gmock, and `<optional>`. Its tests depend on mock filesystems, AST construction, index construction, and server test helpers.

## Integration points

Header/source switching is a user-facing clangd command. The tested logic integrates filesystem heuristics, AST local-declaration extraction, symbol-index declaration/definition locations, dynamic indexing inside `ClangdServer`, and path normalization/case handling.

## Risks

Heuristic extension lists can miss newer source, header, or module suffixes. Index-based voting depends on symbol availability and may return no counterpart if definitions are absent. Tie-breaking by path order is deterministic but can be surprising. Case-sensitivity expectations differ by platform macro, so cross-platform regressions may only appear on specific filesystems. The server integration path also depends on the dynamic index becoming available after document addition.

## Test/build signals

Passing signals include expected optional path results for heuristic cases, exact local declaration sets, expected source/header choices from indexed symbol voting, successful `runSwitchHeaderSource()` through `ClangdServer`, and platform-appropriate case-sensitivity assertions.
