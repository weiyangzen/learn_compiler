# Research: sources/llvm-project/clang-tools-extra/clangd/unittests/SemanticSelectionTests.cpp

## Purpose

This file tests clangd semantic selection ranges and folding ranges. Semantic selection expands a cursor position through syntactically meaningful parent ranges for LSP selection-range support. Folding-range tests validate clangd's pseudo-parser for braces, comments, preprocessor conditionals, macro-sensitive constructs, and pragma regions.

## Important APIs/Data Structures

- `getSemanticRanges(AST, Position)` returns a linked `SelectionRange` chain.
- `runSemanticRanges(Server, File, Points)` exercises the same feature through `ClangdServer`.
- `getFoldingRanges(Code, LineFoldingsOnly)` returns LSP `FoldingRange` objects from the pseudo-parser.
- Helpers `gatherRanges` and `gatherFoldingRanges` flatten linked selection ranges and folding ranges into regular `Range` vectors for annotation comparison.

## Control Flow

`SemanticSelection.All` builds a `TestTU` for each annotated snippet, calls `getSemanticRanges` at the marked point, and compares the innermost-to-outermost range chain to expected annotation ranges. Cases cover single statements, expressions, calls, macro arguments, cursor-on-macro, multi-declarations, comments, empty files, namespace/struct nesting, and cases where no AST node exists at a position.

`RunViaClangdServer` sets up a mock filesystem, header, and source file, adds the document to `ClangdServer`, and verifies server-level semantic ranges for both a real point and an empty selection marker.

`FoldingRanges.PseudoParserWithoutLineFoldings` and `PseudoParserLineFoldingsOnly` compare folding ranges against annotations for compound statements, classes, comments, escaped newlines, preprocessor conditionals, skipped malformed directives, pragma regions, and line-only folding behavior.

## Dependencies

The file depends on clangd `SemanticSelection.h`, `ClangdServer.h`, `Protocol.h`, `SyncAPI.h`, `TestFS.h`, `TestTU.h`, LLVM array/error utilities, and gtest/gmock. The folding tests use only source text and pseudo-parser behavior, while semantic selection uses Clang ASTs and clangd server plumbing.

## Integration Points

The file integrates AST semantic selection with LSP `SelectionRange`, clangd server request plumbing, and text-only folding range generation. It guards client-visible editor features such as expand selection and code folding, including behavior around macros and preprocessor regions.

## Risks

- Folding ranges are produced by a pseudo-parser, so malformed preprocessor input, macro braces, escaped newlines, and comments are sensitive edge cases.
- Selection range expectations are tightly coupled to source range conversion and AST structure.
- The line-folding mode intentionally strips columns in verification, so column-specific regressions are covered only by the non-line-only tests.

## Test/Build Signals

Passing tests indicate stable LSP selection-range chains and folding-range output for representative C++ code, macros, comments, and preprocessor constructs. Failures usually indicate changes in AST range construction, semantic selection expansion, pseudo-parser folding rules, or server request integration.
