# Research: sources/llvm-project/clang/include/clang/Tooling/Refactoring.h

Source group: `group-004817-7aa4db8eb0fb`
Grouped report: `Docs/researches/groups/group-004817-7aa4db8eb0fb_research.md`

## `sources/llvm-project/clang/include/clang/Tooling/Refactoring.h`
- Refactoring-oriented wrapper over `ClangTool` that accumulates multi-file `Replacements` and can apply/save them.
- `RefactoringTool` exposes the replacement map, `runAndSave`, and `applyAllReplacements`; free `formatAndApplyAllReplacements` combines application with formatting cleanup.
- Integration role: bridge between frontend-action execution and persistent source rewrites.
