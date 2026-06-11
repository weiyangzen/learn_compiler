# Research: sources/llvm-project/clang/include/clang/Tooling/Refactoring/Extract/Extract.h

Source group: `group-004817-7aa4db8eb0fb`
Grouped report: `Docs/researches/groups/group-004817-7aa4db8eb0fb_research.md`

## `sources/llvm-project/clang/include/clang/Tooling/Refactoring/Extract/Extract.h`
- Declares the “Extract Function” refactoring rule as a `SourceChangeRefactoringRule`.
- `initiate` takes a `CodeRangeASTSelection` and optional function name, defaulting to `"extracted"`; `createSourceReplacements` is the private execution hook.
- Risk/study note: the header explicitly leaves name-collision handling as a FIXME.
