# Research: sources/llvm-project/clang-tools-extra/clangd/unittests/XRefsTests.cpp

## Purpose
This large GoogleTest file validates clangd cross-reference features implemented around `XRefs.h`: document highlights, go-to-definition/declaration/type, include navigation, implementations, references, non-local declaration discovery, and document links. It uses annotated snippets to lock down semantic behavior across C++, Objective-C++, templates, macros, aliases, includes, preambles, and index-backed results.

## Important APIs/data structures
Key APIs under test include `findDocumentHighlights`, `locateSymbolAt`, `locateSymbolTextually`, `findImplementations`, `findType`, `findReferences`, `getNonLocalDeclRefs`, and `getDocumentLinks`. Test scaffolding centers on `Annotations`, `TestTU`, `TestWorkspace`, `MockFS`, `MockCompilationDatabase`, `ClangdServer`, `MemIndex`, `LocatedSymbol`, `ReferencesResult::Reference`, `DocumentHighlight`, `DocumentLink`, `Range`, `Location`, and matcher helpers such as `sym`, `rangeIs`, `fileIs`, `containerIs`, `attrsAre`, `declRange`, and `defRange`.

## Control flow
The file is organized as independent `TEST` cases. Most tests build an annotated source string, construct a `ParsedAST` with `TestTU::build()`, optionally build or inject an index, call one xref API at each annotation point, and compare returned ranges, URIs, symbol IDs, attributes, and context names with gMock matchers. Larger table-driven blocks iterate many language scenarios; `checkFindRefs` centralizes reference-test setup by translating named annotation ranges into expected `Reference` matchers.

## Dependencies
It depends on clangd test infrastructure (`Annotations`, `TestFS`, `TestTU`, `TestWorkspace`, `SyncAPI`, `Protocol`, `SourceCode`), clangd xref and index code (`XRefs`, `MemIndex`), Clang AST/source APIs, LLVM ADTs/path helpers/errors, and gtest/gmock. Several tests require Objective-C++ mode, C++20 mode, synthetic system headers, or a mock workspace/index.

## Integration points
The tests exercise the user-visible LSP surfaces for definition, declaration, references, documentHighlight, documentLink, type lookup, and include lookup. They also verify integration between AST-only results and index-backed results, preamble/main-file behavior, remote or additional-file references through `TestWorkspace`, relative compile-command paths through `ClangdServer`, and symbol ID propagation from AST/index symbols.

## Risks
The file captures many fragile language edge cases: macro spelling vs expansion locations, Objective-C selector pieces and overrides, template-dependent textual lookup, alias and using-declaration semantics, constructor forwarding, relative build paths, and preamble boundaries. Changes to Clang AST traversal, token spelling, reference classification flags, index merge rules, or URI/range normalization can cause broad regressions here.

## Test/build signals
Built as part of the clangd unit-test binary and discovered through the clangd lit GoogleTest configuration. Passing this file signals that xref behavior is stable across AST-only, index-assisted, server, and workspace test paths; failures usually identify exact annotated code snippets and expected ranges/attributes.
