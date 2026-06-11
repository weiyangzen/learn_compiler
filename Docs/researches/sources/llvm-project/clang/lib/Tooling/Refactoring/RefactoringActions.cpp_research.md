# Research: sources/llvm-project/clang/lib/Tooling/Refactoring/RefactoringActions.cpp

Source group: `group-005008-b084b5d89042`
Grouped report: `Docs/researches/groups/group-005008-b084b5d89042_research.md`

## `sources/llvm-project/clang/lib/Tooling/Refactoring/RefactoringActions.cpp`

- Purpose: registers the concrete refactoring actions exposed by this library and binds them to rule requirements/options.
- Important symbols: option classes `DeclNameOption`, `OldQualifiedNameOption`, `NewQualifiedNameOption`, `NewNameOption`; action classes `ExtractRefactoring`, `LocalRename`; `createRefactoringActions`; `RefactoringAction::createActiveActionRules`.
- Core logic: defines user-facing command strings/descriptions and builds `RefactoringActionRules` via `createRefactoringActionRule`, connecting actions to requirements like `CodeRangeASTSelectionRequirement` or `SourceRangeSelectionRequirement`.
- Dependencies: extract and rename rule implementations, refactoring action/options framework.
- Integration role: action registry/factory layer for clients enumerating available refactorings.
- Risks: comments note duplication between action metadata and rule descriptors; extract action is explicitly labeled WIP.
- Study notes: this is the dispatch surface. If tracing how CLI/client options map to actual rule execution, start here.
