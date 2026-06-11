# Research: sources/llvm-project/clang/unittests/Analysis/CFGBuildResult.h

Source group: `group-006111-cf8e8d12bd4b`
Grouped report: `Docs/researches/groups/group-006111-cf8e8d12bd4b_research.md`

## `sources/llvm-project/clang/unittests/Analysis/CFGBuildResult.h`
- Purpose: provides reusable test scaffolding to build an AST and CFG from code snippets and return structured status/results.
- Important symbols: `BuildResult` status enum, `CFGCallback` matcher callback that calls `CFG::buildCFG`, and template `BuildCFG` wrapper with default compiler args and optional function matcher.
- Dependencies: AST matchers, `clang/Analysis/CFG.h`, `clang/Tooling/Tooling.h`, `ASTUnit`.
- Integration role: shared harness used throughout analysis unit tests; centralizes AST creation, matcher-based function selection, and CFG build options.
- Risks: hard-coded compile args (`-std=c++11`, no delayed template parsing, suppress warnings) may hide language-version-specific behavior; callback keeps only the last matched function’s result.
- Study notes: essential helper for the whole `Analysis` test subtree. If a CFG test behaves oddly, inspect this harness first.
