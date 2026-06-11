# Research: sources/llvm-project/clang/test/CodeGen/2003-10-02-UnionLValueError.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2003-10-02-UnionLValueError.c`
Purpose: regression for passing a union member array as `char*` format string. Key code is `sprintf(buffer, u->s);`; integration is union-member lvalue decay.
