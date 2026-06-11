# Research: sources/llvm-project/clang/lib/Frontend/Rewrite/InclusionRewriter.cpp

Source group: `group-004918-24852780c5bf`
Grouped report: `Docs/researches/groups/group-004918-24852780c5bf_research.md`

## `sources/llvm-project/clang/lib/Frontend/Rewrite/InclusionRewriter.cpp`
Purpose: implement `-frewrite-includes` by replacing textual include directives with the contents they brought in, while preserving enough preprocessor structure and line mapping to keep the result usable.

Important symbols: `InclusionRewriter : PPCallbacks` records `FileIncludes`, `ModuleIncludes`, `ModuleEntryIncludes`, and evaluated `IfConditions`; `FileChanged`, `FileSkipped`, and `InclusionDirective` correlate `#include` directives with actual entered/skipped files or implicit module imports; `Process()` raw-lexes a file buffer and rewrites directives recursively; `CommentOutDirective()` wraps original directives in `#if`/`#else` scaffolding so the original text stays visible but inactive; `WriteLineInfo()` emits GNU line markers or `#line`; `WriteImplicitModuleImport()` and module begin/end handling preserve module semantics in rewritten output.

Dependencies: built on `Preprocessor`, `PPCallbacks`, `Lexer` in raw mode, `SourceManager`, `PreprocessorOutputOptions`, and module metadata. It also uses the predefines file specially via `PredefinesBuffer`.

Integration role: `RewriteIncludesInInput()` first lets the preprocessor fully process the file in directive-only expansion mode to populate callback metadata, then replays the predefines buffer and main file through `Process()` to emit rewritten text. This two-phase design separates semantic include decisions from textual reconstruction.

Risks: correctness depends on callback/raw-lexer alignment by source location; conditional-rewrite logic for `#if` / `#elif` is intentionally invasive and can be tricky around edge cases; line-ending normalization is manual; module begin/end placement and header-guard skips rely on stored maps and comments indicate subtle line-number repair work.

Study notes: this file is the most algorithmic part of rewrite frontend. Start with `RewriteIncludesInInput()`, then study `Process()` and `CommentOutDirective()` together. The predefines-buffer special cases are important for understanding why built-in definitions do not leak into output.
