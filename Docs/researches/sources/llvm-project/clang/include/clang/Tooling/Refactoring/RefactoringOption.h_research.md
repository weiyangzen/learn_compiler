# Research: sources/llvm-project/clang/include/clang/Tooling/Refactoring/RefactoringOption.h

Source group: `group-004817-7aa4db8eb0fb`
Grouped report: `Docs/researches/groups/group-004817-7aa4db8eb0fb_research.md`

## `sources/llvm-project/clang/include/clang/Tooling/Refactoring/RefactoringOption.h`
- Base interface for user-supplied refactoring options, with name/description/requiredness and visitor dispatch.
- `createRefactoringOption<OptionType>()` returns shared ownership because one option instance may be referenced by multiple requirements in the same action.
- Study note: the framework relies on visitor-based type erasure rather than virtual typed getters.
