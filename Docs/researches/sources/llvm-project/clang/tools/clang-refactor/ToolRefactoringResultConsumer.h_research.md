# Research: sources/llvm-project/clang/tools/clang-refactor/ToolRefactoringResultConsumer.h

Source group: `group-006099-3c360a15bee6`
Grouped report: `Docs/researches/groups/group-006099-3c360a15bee6_research.md`

## `sources/llvm-project/clang/tools/clang-refactor/ToolRefactoringResultConsumer.h`
Purpose: TU-aware adapter over `tooling::RefactoringResultConsumer`. Important symbols: `ClangRefactorToolConsumerInterface::beginTU`, `endTU`, and `getDiags`, which stash the active `DiagnosticsEngine`. Dependencies: Clang AST context and refactoring consumer APIs. Integration role: shared base for both normal and test consumers so emitted refactoring diagnostics can be tied to the current translation unit. Risks/study notes: correctness depends on balanced `beginTU`/`endTU` calls; asserts enforce that contract.
