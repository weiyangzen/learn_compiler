# Research: sources/llvm-project/clang/lib/Tooling/Refactoring.cpp

Source group: `group-005008-b084b5d89042`
Grouped report: `Docs/researches/groups/group-005008-b084b5d89042_research.md`

## `sources/llvm-project/clang/lib/Tooling/Refactoring.cpp`

- Purpose: implements `RefactoringTool` orchestration around `ClangTool`, replacement application, and saving rewritten files.
- Important symbols: `RefactoringTool`, `runAndSave`, `applyAllReplacements`, `saveRewrittenFiles`, `formatAndApplyAllReplacements`.
- Core logic: runs frontend actions, builds diagnostics/source manager/rewriter, groups replacements by file, applies them, optionally formats replacement regions with `clang::format`, then overwrites changed files.
- Dependencies: diagnostics, `FileManager`, `SourceManager`, `Rewriter`, `clang::format`, lexer/rewrite infrastructure.
- Integration role: high-level API used by refactoring tools to collect `Replacements` and materialize them into source edits.
- Risks: `runAndSave` prints only a generic “Skipped some replacements.” on partial application; formatting errors abort the helper; file overwrite is all-or-nothing per rewriter state.
- Study notes: this file is mostly plumbing; the real edit semantics live in replacement grouping/application and format helpers.
