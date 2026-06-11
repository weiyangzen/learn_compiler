# Research: sources/llvm-project/clang/test/CodeGen/packed-union.c

Source group: `group-005772-78372921834f`
Grouped report: `Docs/researches/groups/group-005772-78372921834f_research.md`

## `sources/llvm-project/clang/test/CodeGen/packed-union.c`
Purpose: checks LLVM type layout for a packed union containing a packed struct and an `unsigned`.  
Important symbols/configuration: packed `attrs`, packed union `attr_union`, global `u`; check expects literal LLVM type `<{ i32, i8 }>` inside union representation.  
Dependencies/integration: packed aggregate layout and union IR type formation.  
Risks/study notes: compact ABI layout sanity test.
