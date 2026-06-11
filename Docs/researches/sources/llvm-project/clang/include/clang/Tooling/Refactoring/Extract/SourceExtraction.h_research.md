# Research: sources/llvm-project/clang/include/clang/Tooling/Refactoring/Extract/SourceExtraction.h

Source group: `group-004817-7aa4db8eb0fb`
Grouped report: `Docs/researches/groups/group-004817-7aa4db8eb0fb_research.md`

## `sources/llvm-project/clang/include/clang/Tooling/Refactoring/Extract/SourceExtraction.h`
- Small helper API for semicolon handling during extraction refactorings.
- `ExtractionSemicolonPolicy::compute` decides whether semicolons are needed in the extracted function and/or original function, based on a `Stmt`, extracted range, source manager, and language options.
- Integration role: isolates a syntax-sensitive edge case from the larger extraction implementation.
