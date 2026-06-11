# Research: sources/llvm-project/clang/include/clang/Tooling/FixIt.h

Source group: `group-004817-7aa4db8eb0fb`
Grouped report: `Docs/researches/groups/group-004817-7aa4db8eb0fb_research.md`

## `sources/llvm-project/clang/include/clang/Tooling/FixIt.h`
- Small templated utility layer for creating `FixItHint`s from AST nodes/source ranges and extracting exact source text.
- Core helpers are `getText`, `createRemoval`, and two `createReplacement` overloads; internal overload set normalizes `SourceRange`, `SourceLocation`, and arbitrary node inputs.
- Integration role: convenience API for diagnostics/refactorings that stay within one TU and do not need `Replacement` bookkeeping.
