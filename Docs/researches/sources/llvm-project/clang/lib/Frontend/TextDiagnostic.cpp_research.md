# Research: sources/llvm-project/clang/lib/Frontend/TextDiagnostic.cpp

Source group: `group-004920-c5b1d44ce371`
Grouped report: `Docs/researches/groups/group-004920-c5b1d44ce371_research.md`

## `sources/llvm-project/clang/lib/Frontend/TextDiagnostic.cpp`
Purpose: implements rich terminal formatting for diagnostics, including locations, wrapped messages, carets, source snippets, syntax coloring, and parseable fix-it output. Important symbols include the byte/column mapping helpers (`Bytes`, `Columns`, `SourceColumnMap`), text normalization (`printableTextForNextCharacter`, `expandTabs`), snippet selection/highlighting (`selectInterestingSourceRegion`, `highlightLines`, `highlightRange`), and renderer methods such as `emitDiagnosticLoc()`, `emitSnippetAndCaret()`, `emitSnippet()`, and `emitParseableFixits()`. Dependencies are heavy: `SourceManager`, `Lexer`, `Preprocessor`, locale/UTF handling, and `DiagnosticOptions`; integration role is the core rendering engine used by `TextDiagnosticPrinter`. Risks/study notes: this file is correctness-sensitive around UTF-8, tabs, multicolumn glyphs, and truncation; output varies by format (`Clang`, `MSVC`, `Vi`, `SARIF`), syntax highlighting is disabled in some PP states to avoid recursive diagnostics, and parseable fix-its deliberately bail on macro locations.
