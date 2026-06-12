# Research: sources/llvm-project/clang-tools-extra/clangd/Format.cpp

## Purpose
Implements clangd's incremental format-on-type logic on top of clang-format, including synthetic edits, cursor placeholders, bracket completion for parser recovery, and cursor-preserving replacement splitting.

## Important APIs and Data Structures
Internal `IncrementalChanges` contains pre-format edits, format ranges, and cursor placeholder text. `closeBrackets()` appends synthetic comment/bracket closers for well-formed formatting input. `getIncrementalChangesAfterNewline()` handles newline-specific edits. `split()` divides replacements around the old/new cursor relation. Public APIs are `formatIncremental()` and `transformCursorPosition()`.

## Control Flow
`formatIncremental()` derives incremental edits, adjusts style for newline behavior, applies pre-formatting edits, truncates code after relevant ranges, inserts a cursor placeholder, appends bracket closers, runs clang-format on selected ranges, drops edits beyond the real format limit, composes pre-format/placeholder/format/removal edits, tracks final cursor position, and splits merged replacements at the cursor. `transformCursorPosition()` walks sorted replacements and shifts or clamps the cursor.

## Dependencies
Uses clang `SourceManager`, lexer tokens, clang-format APIs, tooling replacements, LLVM Unicode column-width support, and clangd logging.

## Integration Points
Backs LSP formatting-on-type behavior and any clangd caller that wants localized formatting after user text insertion.

## Risks
Incremental formatting relies on placeholder text and synthetic bracket closure, so parser recovery can affect results. Overlapping clang-format edits past the limit are mostly discarded/logged. Unicode and tab width calculations affect comment continuation alignment.

## Test and Build Signals
Tests should cover split line comments, editor-added indentation removal, `{}` newline expansion, incomplete code with open brackets/comments, unicode/tab column alignment, replacement composition, and cursor preservation.
