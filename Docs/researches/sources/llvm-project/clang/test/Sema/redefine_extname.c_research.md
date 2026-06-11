# Research: sources/llvm-project/clang/test/Sema/redefine_extname.c

Source group: `group-006056-8e97418c9a1a`
Grouped report: `Docs/researches/groups/group-006056-8e97418c9a1a_research.md`

## `sources/llvm-project/clang/test/Sema/redefine_extname.c`
Tests that `#pragma redefine_extname` only applies to external C declarations. The visible case is a `static` function that should warn rather than be renamed, plus an unrelated `__int128_t` redefinition error that likely keeps parser state honest. Integration is pragma applicability checking.
