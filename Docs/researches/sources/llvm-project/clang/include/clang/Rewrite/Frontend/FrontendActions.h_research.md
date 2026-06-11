# Research: sources/llvm-project/clang/include/clang/Rewrite/Frontend/FrontendActions.h

Source group: `group-004808-4349ccab312c`
Grouped report: `Docs/researches/groups/group-004808-4349ccab312c_research.md`

## `sources/llvm-project/clang/include/clang/Rewrite/Frontend/FrontendActions.h`
- Purpose: frontend action declarations that expose rewrite features as compiler actions.
- Important symbols: `HTMLPrintAction`, `FixItAction`, `FixItRecompile`, `RewriteObjCAction`, `RewriteMacrosAction`, `RewriteTestAction`, `RewriteIncludesAction`.
- Dependencies/integration/risk: integrates with `CompilerInstance`/`FrontendAction` lifecycle; `FixItAction` owns `FixItRewriter`/options across `BeginSourceFileAction` and `EndSourceFileAction`, and `FixItRecompile` wraps another action using rewritten temporary files.
