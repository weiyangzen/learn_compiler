# Research: sources/llvm-project/clang/test/CodeGen/2002-02-17-ArgumentAddress.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2002-02-17-ArgumentAddress.c`
Purpose: broad ABI/codegen smoke for parameter passing, address-taking, arrays, and struct returns. Important symbols are `abc(&Z)`, `struct Test`, by-value struct args/returns, local array `B[200]`, and `struct STest2`; integration role is many small ABI cases in one file; risk is silent calling-convention or aggregate-lowering regressions.
