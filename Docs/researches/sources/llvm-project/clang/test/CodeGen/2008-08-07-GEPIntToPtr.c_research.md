# Research: sources/llvm-project/clang/test/CodeGen/2008-08-07-GEPIntToPtr.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2008-08-07-GEPIntToPtr.c`
Purpose: regression for constant offset calculation across int-to-ptr/pointer arithmetic folded into a char constant. Key symbol is `const struct A Foo = { ... }`; check expects `i8 1`.
