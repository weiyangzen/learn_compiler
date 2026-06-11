# Research: sources/llvm-project/clang/test/PCH/Inputs/working-directory-1.h

Source group: `group-006018-3f292ff1ab60`
Grouped report: `Docs/researches/groups/group-006018-3f292ff1ab60_research.md`

## `sources/llvm-project/clang/test/PCH/Inputs/working-directory-1.h`
Purpose: simple template fixture for working-directory/source-location tests. Important symbol is template `A<T>` with a constructor containing local variable `a`. Dependencies/integration: source file path handling in ASTs. Risk/study note: local statement positions may matter more than semantics.
