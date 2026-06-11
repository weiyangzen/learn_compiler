# Research: sources/llvm-project/clang/lib/Frontend/Rewrite/FrontendActions.cpp

Source group: `group-004918-24852780c5bf`
Grouped report: `Docs/researches/groups/group-004918-24852780c5bf_research.md`

## `sources/llvm-project/clang/lib/Frontend/Rewrite/FrontendActions.cpp`
Purpose: define frontend actions for HTML printing, fix-it application/recompile, macro rewriting, rewrite tests, Objective-C rewriting, and include/import rewriting.

Important symbols: `HTMLPrintAction::CreateASTConsumer()` creates `CreateHTMLPrinter`; `FixItAction` constructs `FixItRewriter` in `BeginSourceFileAction()` and flushes rewrites in `EndSourceFileAction()`; `FixItRewriteInPlace`, `FixItActionSuffixInserter`, and `FixItRewriteToTemp` implement `FixItOptions` strategies; `FixItRecompile::BeginInvocation()` runs a silent syntax-only pass with fix-its, writes rewritten files, resets diagnostics/source/file managers, and remaps rewritten files into `PreprocessorOptions` for a second compilation; `RewriteIncludesAction::RewriteImportsListener` listens to loaded module files and recursively rewrites them with nested `CompilerInstance`s; `RewriteIncludesAction` handles module-map preambles and import-rewrite setup.

Dependencies: uses frontend action base classes, `CompilerInstance`, output file creation helpers, `FixItRewriter`, rewrite helper factories, `ASTReader` / `ModuleManager`, crash recovery, and preprocessor output options.

Integration role: this is the action-level entrypoint wiring user-facing flags to implementation pieces in the rewrite frontend library. It also shows how Clang reuses compiler instances and remapped files to perform “fix then recompile” workflows.

Risks: `FixItRecompile::BeginInvocation()` explicitly drops `Execute()` errors with `consumeError`; it manually nulls out source/file managers between phases, so lifecycle coupling matters; recursive module rewrite runs nested compilation under crash recovery and depends on shared output stream lifetime via `weak_ptr`.

Study notes: this file is best read as orchestration. The most interesting path is `RewriteIncludesAction` because it combines preprocessor rewriting with serialized module traversal and nested compiler execution.
