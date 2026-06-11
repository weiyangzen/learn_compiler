# Research: sources/llvm-project/clang/test/CodeGen/2007-02-04-AddrLValue.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2007-02-04-AddrLValue.c`
Purpose: similar address-lvalue regression using compound literal and cast to `char*`. Key initializer is `((char *)&((T3) {1, (char *) 1}))`; risk is temporary-address constant formation.
