# Research: sources/llvm-project/clang/test/CodeGen/fp128_complex.c

Source group: `group-005767-51fcee18b3f6`
Grouped report: `Docs/researches/groups/group-005767-51fcee18b3f6_research.md`

## `sources/llvm-project/clang/test/CodeGen/fp128_complex.c`
Purpose: validates library-call lowering for compound assignment on `_Complex long double` for AArch64. Symbols are globals `a,b,c,d` and function `test_fp128_compound_assign`; checks expect calls to `__multc3` and `__divtc3`. Dependencies are target ABI rules for complex `fp128` arithmetic and compiler-rt/libgcc helper selection. Integration role is ABI correctness, not optimization; risk is selecting the wrong helper or scalarizing incorrectly.
