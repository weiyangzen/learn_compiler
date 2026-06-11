# Research: sources/llvm-project/clang/test/CodeGen/2003-11-01-EmptyStructCrash.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2003-11-01-EmptyStructCrash.c`
Purpose: checks empty-struct globals can have their address taken. Important symbols are typedef `the_coolest_struct_in_the_world`, extern `xyzzy`, and `return &xyzzy;`; risk is zero-sized object address semantics.
