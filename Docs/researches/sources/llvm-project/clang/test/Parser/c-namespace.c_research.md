# Research: sources/llvm-project/clang/test/Parser/c-namespace.c

Source group: `group-006019-712e0a0755ad`
Grouped report: `Docs/researches/groups/group-006019-712e0a0755ad_research.md`

## `sources/llvm-project/clang/test/Parser/c-namespace.c`
Purpose: minimal C namespace test proving a struct tag and an ordinary identifier can share the same spelling. `struct XXX; int XXX;` inside a function should parse. Integration role is C’s separate tag and ordinary identifier namespaces.
