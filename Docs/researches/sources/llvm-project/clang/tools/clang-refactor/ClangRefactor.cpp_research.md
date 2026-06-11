# Research: sources/llvm-project/clang/tools/clang-refactor/ClangRefactor.cpp

Source group: `group-006099-3c360a15bee6`
Grouped report: `Docs/researches/groups/group-006099-3c360a15bee6_research.md`

## `sources/llvm-project/clang/tools/clang-refactor/ClangRefactor.cpp`
Purpose: CLI driver for invoking Clang refactoring actions/rules as subcommands and applying resulting `AtomicChanges`. Important symbols: `SourceSelectionArgument` hierarchy parses `-selection`; `RefactoringActionSubcommand` materializes per-action command-line options; `ClangRefactorTool` selects the active action/rule, runs a TU callback through a custom `FrontendActionFactory`, and applies changes. Dependencies: Clang tooling/refactoring APIs, `TestSupport.h`, `CommonOptionsParser`, `ClangTool`, diagnostics, and rewrite/application helpers. Integration role: generic host for registered refactoring actions, including normal user flows and selection-driven test flows. Risks/study notes: rule matching depends on option presence and selection parsing; `applySourceChanges` is explicitly noted as effectively single-file oriented; there is a likely ignored error path where `parseSelectionArgument()` return value is not used directly in rule selection.
