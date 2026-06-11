# Research: sources/llvm-project/clang/include/clang/Tooling/Refactoring/RefactoringActionRules.h

Source group: `group-004817-7aa4db8eb0fb`
Grouped report: `Docs/researches/groups/group-004817-7aa4db8eb0fb_research.md`

## `sources/llvm-project/clang/include/clang/Tooling/Refactoring/RefactoringActionRules.h`
- Public helpers for constructing rule wrappers from rule types plus requirements, and base classes for common result kinds.
- `createRefactoringActionRule` is the templated factory; `SourceChangeRefactoringRule` and `FindSymbolOccurrencesRefactoringRule` adapt typed result methods to `RefactoringResultConsumer`.
- Integration role: shared glue that keeps rule implementations focused on typed outputs instead of initiation mechanics.
