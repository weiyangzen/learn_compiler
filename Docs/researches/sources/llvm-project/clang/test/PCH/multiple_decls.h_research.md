# Research: sources/llvm-project/clang/test/PCH/multiple_decls.h

Source group: `group-006019-712e0a0755ad`
Grouped report: `Docs/researches/groups/group-006019-712e0a0755ad_research.md`

## `sources/llvm-project/clang/test/PCH/multiple_decls.h`
Helper header defining `struct wide` plus `int wide(char)` and `struct narrow` plus `char narrow(int)`. It deliberately stresses separate C namespaces sharing the same spelling. Integration role is to seed the declarations used in the corresponding PCH test.
