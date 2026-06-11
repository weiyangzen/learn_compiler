# Research: sources/llvm-project/clang/include/clang/Frontend/FrontendAction.h

Source group: `group-004803-90130392681e`
Grouped report: `Docs/researches/groups/group-004803-90130392681e_research.md`

## `sources/llvm-project/clang/include/clang/Frontend/FrontendAction.h`
- Purpose: base execution contract for one frontend action over one input.
- Important symbols/configuration: lifecycle hooks `PrepareToExecuteAction`, `CreateASTConsumer`, `BeginInvocation`, `BeginSourceFileAction`, `ExecuteAction`, `EndSourceFileAction`, `shouldEraseOutputFiles`; state for `CurrentInput`, optional `CurrentASTUnit`, and attached `CompilerInstance`; capability queries (`usesPreprocessorOnly`, `hasPCHSupport`, `hasASTFileSupport`, `hasIRSupport`, `hasCodeCompletionSupport`).
- Dependencies/integration/risk/study notes: this is the main seam between `CompilerInstance` and concrete operations. Preprocessed input handling toggles macro expansion state in `BeginSourceFileAction`/`EndSourceFileAction`, so custom actions that override them must preserve that behavior when relevant.
