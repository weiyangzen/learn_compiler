# Research: sources/llvm-project/clang/test/PCH/nonvisible-external-defs.c

Source group: `group-006019-712e0a0755ad`
Grouped report: `Docs/researches/groups/group-006019-712e0a0755ad_research.md`

## `sources/llvm-project/clang/test/PCH/nonvisible-external-defs.c`
Purpose: tests that an external declaration hidden inside a function body within a PCH still participates in later redeclaration checking. The source redeclares `g` with a conflicting signature and expects a note back into `nonvisible-external-defs.h`. Integration role is external decl visibility/reachability after deserialization.
