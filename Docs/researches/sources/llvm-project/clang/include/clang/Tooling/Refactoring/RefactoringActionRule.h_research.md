# Research: sources/llvm-project/clang/include/clang/Tooling/Refactoring/RefactoringActionRule.h

Source group: `group-004817-7aa4db8eb0fb`
Grouped report: `Docs/researches/groups/group-004817-7aa4db8eb0fb_research.md`

## `sources/llvm-project/clang/include/clang/Tooling/Refactoring/RefactoringActionRule.h`
- Base interfaces for refactoring rules and their richer wrappers.
- `RefactoringActionRuleBase` defines invocation against a `RefactoringResultConsumer`; `RefactoringActionRule` adds selection-requirement reporting and option visitation for initiation-time tooling/UI.
- Study note: the commented-out static `describe()` hint shows description is rule-type-specific, not purely virtual in the base.
