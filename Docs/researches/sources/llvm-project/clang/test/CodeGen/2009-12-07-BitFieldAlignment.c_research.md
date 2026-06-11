# Research: sources/llvm-project/clang/test/CodeGen/2009-12-07-BitFieldAlignment.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2009-12-07-BitFieldAlignment.c`
Purpose: checks bitfield accesses in a struct use the containing object’s natural alignment. Key symbol is `a->e = 0;` in `struct S`; checks expect aligned load/store at 4 bytes.
