# Research: sources/llvm-project/clang/test/CodeGen/2002-02-13-TypeVarNameCollision.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2002-02-13-TypeVarNameCollision.c`
Purpose: checks separate namespaces for typedef/type tags and variables in IR generation. Important symbols are `struct foo`, typedef `FOO`, static variable `foo[100]`; integration role is symbol-table handling during emission; risk is global/type naming collision.
