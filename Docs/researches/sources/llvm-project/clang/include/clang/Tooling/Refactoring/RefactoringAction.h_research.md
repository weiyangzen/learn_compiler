# Research: sources/llvm-project/clang/include/clang/Tooling/Refactoring/RefactoringAction.h

Source group: `group-004817-7aa4db8eb0fb`
Grouped report: `Docs/researches/groups/group-004817-7aa4db8eb0fb_research.md`

## `sources/llvm-project/clang/include/clang/Tooling/Refactoring/RefactoringAction.h`
- Abstract umbrella for a user-visible refactoring command that groups one or more related refactoring rules.
- `getCommand`, `getDescription`, and `createActionRules` define the action surface; `createActiveActionRules` materializes the rule set, and `createRefactoringActions()` enumerates all available actions.
- Integration role: separates UI/command identity from concrete rule implementations.
