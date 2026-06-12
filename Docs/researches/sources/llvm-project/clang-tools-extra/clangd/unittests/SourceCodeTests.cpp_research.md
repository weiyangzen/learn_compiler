# Research: sources/llvm-project/clang-tools-extra/clangd/unittests/SourceCodeTests.cpp

## Purpose

This file tests low-level clangd source-code utilities: LSP offset/position conversion, UTF encodings, source locations, identifier and word collection, spelled-word detection, namespace visibility, macro lookup, main-file checks, half-open file ranges, include hash locations, insertion-point eligibility, header/keyword heuristics, incremental text-change application, and format-style language guessing.

## Important APIs/Data Structures

- Position/offset APIs: `lspLength`, `positionToOffset`, `offsetToPosition`, `sourceLocationInMainFile`, and `sourceLocToPosition`.
- Source analysis helpers: `isReservedName`, `collectIdentifiers`, `collectWords`, `SpelledWord::touching`, `visibleNamespaces`, `locateMacroAt`, `isInsideMainFile`, `toHalfOpenFileRange`, `includeHashLoc`, `getEligiblePoints`, `collectIdentifierRanges`, `isHeaderFile`, `isKeyword`, and `isSpelledInSource`.
- Text edit APIs: `TextDocumentContentChangeEvent`, `applyChange`, and helper `stepByStep`.
- Test scaffolding includes `SourceManagerForFile`, `TestTU`, `ParsedAST`, `Annotations`, `MockFS`, `LangOptions`, and clang-format style utilities.

## Control Flow

Encoding tests exercise UTF-16, UTF-8, and UTF-32 behavior against ASCII, BMP, astral characters, and invalid UTF-8. Source-location tests convert annotated positions into `SourceLocation`s and verify error handling for invalid lines/columns.

Identifier/word tests check token extraction from code, comments, strings, disabled preprocessor sections, and macro spelling/expansion. Namespace and eligible-point tests parse partial source text to determine visible namespaces and safe insertion points for a fully qualified symbol. Macro and main-file tests build `TestTU` instances with headers, command-line macros, and macro expansions to verify whether locations are considered main-file or header-file content.

Range tests convert Clang AST ranges through macro expansions into file ranges, including pathological preprocessor includes. Incremental edit tests apply annotated replacement sequences and verify invalid ranges, mismatched `rangeLength`, Neovim compatibility heuristics, and out-of-bounds diagnostics. The format-style test checks Objective-C versus C++ language guessing for `.mm` and ambiguous `.h` files.

## Dependencies

The file depends on clangd `SourceCode.h`, `Protocol.h`, `TestTU.h`, `support/Context.h`, Clang `LangOptions`, `SourceLocation`, token kinds, clang-format APIs, LLVM annotations/error matchers, and gtest/gmock. It also uses clangd's current offset-encoding context value.

## Integration Points

These utilities underpin many clangd features: diagnostics, edits, rename, selection, hover, formatting, code completion, include handling, macro navigation, and LSP synchronization. The tests integrate raw source text, Clang source managers, token buffers, preprocessor state, AST source ranges, and LSP protocol structures.

## Risks

- Offset conversion is encoding-sensitive; regressions can surface only for non-ASCII or invalid UTF-8 inputs.
- Macro and half-open range behavior depends on Clang's spelling/expansion location model.
- Namespace parsing and eligible insertion points are heuristic over source text, so malformed code and partially written files are important edge cases.
- Incremental edit compatibility includes client-specific heuristics; changes can affect real LSP clients even if strict protocol behavior remains valid.

## Test/Build Signals

Passing tests indicate that clangd's source-coordinate conversions and source utilities remain stable across encodings, macros, malformed code, and incremental document updates. Failures often affect multiple user-visible features because these helpers are shared infrastructure.
