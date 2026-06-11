# Research: sources/llvm-project/clang/include/clang/Tooling/Refactoring/RefactoringActionRuleRequirements.h

Source group: `group-004817-7aa4db8eb0fb`
Grouped report: `Docs/researches/groups/group-004817-7aa4db8eb0fb_research.md`

## `sources/llvm-project/clang/include/clang/Tooling/Refactoring/RefactoringActionRuleRequirements.h`
- Declares the requirement system that gates whether a refactoring rule can be initiated and what constructor arguments it receives.
- Built-in requirements cover source selection (`SourceRangeSelectionRequirement`, `ASTSelectionRequirement`, `CodeRangeASTSelectionRequirement`) and option extraction via `OptionRequirement<OptionType>`.
- Integration/risk: each requirement returns `Expected<T>` and can produce `DiagnosticError`s through `RefactoringRuleContext`; this is the main rule-selection contract.
