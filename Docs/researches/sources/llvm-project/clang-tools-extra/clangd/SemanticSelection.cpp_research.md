# Research: sources/llvm-project/clang-tools-extra/clangd/SemanticSelection.cpp

## Purpose

`SemanticSelection.cpp` implements semantic selection ranges and folding ranges for clangd. Semantic selection uses AST selection ancestry around the cursor, while folding ranges use clangd's lightweight pseudoparser and token utilities so folding does not require a full AST.

## Important APIs/Data Structures

- `getSemanticRanges(ParsedAST&, Position)` returns an LSP `SelectionRange` linked list from the innermost interesting AST node to outer nodes.
- `getFoldingRanges(const std::string&, bool)` returns LSP `FoldingRange` entries for preprocessor regions, bracketed regions, adjacent comments, and `#pragma region` blocks.
- `PragmaRegionFinder` walks `DirectiveTree` chunks and records token ranges between `#pragma region` and `#pragma endregion`.
- Local helpers convert token offsets to `Position`, add non-empty folding ranges, and avoid consecutive duplicate selection ranges.

## Control Flow

For semantic selection, the function converts the LSP position to a main-file byte offset, builds a right-biased `SelectionTree`, walks from `commonAncestor()` through parents, skips the translation unit, converts each AST source range to a half-open main-file range, and links the resulting ranges into LSP's parent chain. If no semantic range exists, it returns an empty range at the cursor.

For folding, the file lexes source into a token stream, parses directives, chooses active conditional branches, adds paired preprocessor directive folds, strips directives, cooks and pairs bracket tokens, adds multiline bracket folds, merges consecutive line/block comments, and finally adds pragma-region folds found by `PragmaRegionFinder`. `LineFoldingOnly` adjusts end lines so editors fold whole lines.

## Dependencies

The file depends on `ParsedAST`, `SelectionTree`, `SourceCode` offset/range conversions, clangd pseudoparser utilities (`support/Token.h`, `DirectiveTree.h`, `Bracket.h`), Clang syntax token APIs, and LSP protocol types. It uses LLVM `Expected` for error propagation from invalid positions.

## Integration Points

`getSemanticRanges()` backs the LSP selection range feature. `getFoldingRanges()` backs editor folding without waiting for AST construction. The folding logic integrates with preprocessor directive parsing and generic language options, so it can provide structure even for partially invalid C++ code.

## Risks

Selection depends on source ranges being convertible to main-file half-open ranges; macro or header ranges are skipped. Right-biased selection affects behavior at token boundaries. Folding ranges are heuristic: disabled preprocessor regions are not folded, bracket pairing depends on the pseudoparser, and pragma-region matching ignores unmatched endings. Line-only folding changes end positions and can produce subtle off-by-one behavior.

## Test/Build Signals

Build signals include `SemanticSelection.cpp` in clangd's CMake source list. Unit coverage is indicated by `SemanticSelectionTests.cpp`. Behavioral signals include valid empty selection fallback, no selection ranges outside the main file, stable nesting order, folding ranges only spanning multiple lines, and correct handling of comments, brackets, preprocessor regions, and pragma regions.
