# Research: sources/llvm-project/clang/lib/Rewrite/HTMLRewrite.cpp

Source group: `group-004958-997bc262123f`
Grouped report: `Docs/researches/groups/group-004958-997bc262123f_research.md`

## `sources/llvm-project/clang/lib/Rewrite/HTMLRewrite.cpp`
- Purpose: converts source buffers into HTML with escaping, line numbering, syntax highlighting, macro-expansion highlighting, and optional header/footer generation.
- Important symbols: `HighlightRange`, `EscapeText`, `AddLineNumbers`, `AddHeaderFooterInternalBuiltinCSS`, `SyntaxHighlight`, `HighlightMacros`, and `RelexRewriteCache` for caching highlight spans.
- Dependencies/integration: uses `Rewriter` edit buffers, `SourceManager`, raw `Lexer`, `Preprocessor`, `TokenConcatenation`, and HTML/CSS emitted inline; syntax highlighting re-lexes raw tokens, macro highlighting reuses a mutated `Preprocessor`.
- Risks/study notes: macro highlighting uses `const_cast<Preprocessor&>` and temporarily swaps diagnostics/pragmas, which is explicitly called a “huge hack”; formatting logic is offset-based, so correctness depends on stable file-local offsets and careful ordering of rewrites.
