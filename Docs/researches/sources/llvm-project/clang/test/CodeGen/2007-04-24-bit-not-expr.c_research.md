# Research: sources/llvm-project/clang/test/CodeGen/2007-04-24-bit-not-expr.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2007-04-24-bit-not-expr.c`
Purpose: regression for bitwise-not/xor style pointer mangling via integer casts. Key code is `bar(((void *)((unsigned long)(cd) ^ -1)));`; integration is ptr-int roundtrip handling.
