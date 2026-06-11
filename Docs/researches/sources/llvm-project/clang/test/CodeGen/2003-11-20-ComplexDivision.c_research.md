# Research: sources/llvm-project/clang/test/CodeGen/2003-11-20-ComplexDivision.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2003-11-20-ComplexDivision.c`
Purpose: smoke test for complex/scalar division. Key code is `C / D;` with `__complex__ double C`; integration is libcall or IR complex arithmetic lowering.
