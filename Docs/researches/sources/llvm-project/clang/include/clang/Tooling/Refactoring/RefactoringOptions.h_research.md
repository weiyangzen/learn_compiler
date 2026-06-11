# Research: sources/llvm-project/clang/include/clang/Tooling/Refactoring/RefactoringOptions.h

Source group: `group-004817-7aa4db8eb0fb`
Grouped report: `Docs/researches/groups/group-004817-7aa4db8eb0fb_research.md`

## `sources/llvm-project/clang/include/clang/Tooling/Refactoring/RefactoringOptions.h`
- Provides concrete optional/required option templates built on `RefactoringOption`.
- `OptionalRefactoringOption<T>` stores `std::optional<T>` and dispatches through the visitor; `RequiredRefactoringOption<T>` tightens the getter and `isRequired()`.
- Integration role: reusable typed storage layer for `OptionRequirement`.
