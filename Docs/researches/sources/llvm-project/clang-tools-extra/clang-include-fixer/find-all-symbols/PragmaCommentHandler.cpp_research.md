# Research: sources/llvm-project/clang-tools-extra/clang-include-fixer/find-all-symbols/PragmaCommentHandler.cpp

## Purpose
This file implements comment scanning for IWYU private include pragmas so symbol indexing records the public header instead of the private defining header.

## Important APIs and Data Structures
`PragmaCommentHandler::HandleComment` receives a `Preprocessor` and `SourceRange`. It uses `Lexer::getSourceText`, `CharSourceRange`, `StringRef`, and `HeaderMapCollector::addHeaderMapping`.

## Control Flow
Each comment is converted to source text. The handler searches for the literal `// IWYU pragma: private, include `. If absent, it returns `false` so preprocessing continues. If present, it trims quotes or angle brackets from the following path and adds a mapping from the current file name to the remapping target, then still returns `false`.

## Dependencies
It depends on `PragmaCommentHandler.h`, `FindAllSymbols.h`, `HeaderMapCollector`, Clang lexer/preprocessor APIs, and LLVM string utilities.

## Integration Points
The collector mapping is later consumed by include path resolution, allowing private headers to contribute symbols under public include names in the YAML database.

## Risks
The parser is literal and comment-format-sensitive. It ignores block pragma variants and does not validate that `Collector` is non-null. Trimming removes only boundary quote/angle characters.

## Test/Build Signals
Tests should feed comments through a preprocessor callback and verify mapping creation, no-op behavior for unrelated comments, and quoted versus angled include spelling.
