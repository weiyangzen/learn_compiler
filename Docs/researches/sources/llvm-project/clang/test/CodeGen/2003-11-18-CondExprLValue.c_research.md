# Research: sources/llvm-project/clang/test/CodeGen/2003-11-18-CondExprLValue.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2003-11-18-CondExprLValue.c`
Purpose: smoke test for field access off a conditional expression returning structs. Key code is `(addr ? prot : ((pgprot_t) { 0x001 } )).pgprot;`; integration is conditional lvalue/rvalue handling.
