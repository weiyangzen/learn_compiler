# Research: sources/llvm-project/clang/lib/Frontend/Rewrite/HTMLPrint.cpp

Source group: `group-004918-24852780c5bf`
Grouped report: `Docs/researches/groups/group-004918-24852780c5bf_research.md`

## `sources/llvm-project/clang/lib/Frontend/Rewrite/HTMLPrint.cpp`
Purpose: pretty-print the main source file as HTML, optionally with syntax and macro highlighting.

Important symbols: internal `HTMLPrinter : ASTConsumer` owns a `Rewriter`, output stream, and `Preprocessor&`; `CreateHTMLPrinter()` is the factory; `Initialize()` seeds the rewriter with source manager and language options; `HandleTranslationUnit()` aborts on prior diagnostics, derives the main file name from file entry or buffer identifier, applies HTML rewrite helpers (`AddLineNumbers`, `AddHeaderFooterInternalBuiltinCSS`, optional `SyntaxHighlight`, optional `HighlightMacros`, then `EscapeText`), and writes the final rewrite buffer.

Dependencies: depends on AST lifecycle, `Preprocessor`, `Rewrite/Core/HTMLRewrite.h`, and `Rewriter`. It only touches the main file buffer and does not synthesize an AST-driven HTML structure beyond frontend helpers.

Integration role: used by `HTMLPrintAction` to turn parsed source into a standalone HTML rendering. The AST is mainly a timing hook; the actual transformation is text/rewrite driven.

Risks: output is suppressed entirely if diagnostics already report an error; highlighting depends on a live preprocessor, so deserialized-AST scenarios may have reduced behavior; the code copies the rewrite buffer into a temporary heap buffer before writing, which is simple but not especially memory-efficient.

Study notes: the real formatting logic lives in the `html::` helper functions, not here. This file is mostly action plumbing plus ordered application of those rewrite passes.
