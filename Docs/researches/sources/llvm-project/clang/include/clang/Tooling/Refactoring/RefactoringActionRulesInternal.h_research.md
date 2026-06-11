# Research: sources/llvm-project/clang/include/clang/Tooling/Refactoring/RefactoringActionRulesInternal.h

Source group: `group-004817-7aa4db8eb0fb`
Grouped report: `Docs/researches/groups/group-004817-7aa4db8eb0fb_research.md`

## `sources/llvm-project/clang/include/clang/Tooling/Refactoring/RefactoringActionRulesInternal.h`
- Internal template machinery behind `createRefactoringActionRule`.
- Handles evaluation of all requirements, first-error extraction, option visitation, type-trait checks (`HasBaseOf`, `AreBaseOf`), construction of the concrete rule via `RuleType::initiate`, and final invocation.
- Study note: requirement evaluation results are moved out of `Expected<>` into the rule constructor, so rule `initiate` signatures must align exactly with requirement result types.
