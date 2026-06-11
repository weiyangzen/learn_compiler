# Research: sources/llvm-project/clang/include/clang/Rewrite/Core/HTMLRewrite.h

Source group: `group-004808-4349ccab312c`
Grouped report: `Docs/researches/groups/group-004808-4349ccab312c_research.md`

## `sources/llvm-project/clang/include/clang/Rewrite/Core/HTMLRewrite.h`
- Purpose: API for rewriting source into HTML with escaping, highlighting, line numbers, and macro/syntax annotations.
- Important symbols: `instantiateRelexRewriteCache`, `HighlightRange` overloads, `EscapeText` overloads, `AddLineNumbers`, `AddHeaderFooterInternalBuiltinCSS`, `SyntaxHighlight`, `HighlightMacros`.
- Dependencies/integration/risk: depends on `Rewriter`, `Preprocessor`, `SourceLocation`, `llvm::RewriteBuffer`; cache reuse avoids re-lexing repeated files, but cache correctness depends on `FileID`/source-location stability across the TU.
