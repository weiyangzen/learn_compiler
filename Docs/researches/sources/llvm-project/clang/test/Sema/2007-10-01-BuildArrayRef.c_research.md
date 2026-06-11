# Research: sources/llvm-project/clang/test/Sema/2007-10-01-BuildArrayRef.c

Source group: `group-006030-054dac8a6db5`
Grouped report: `Docs/researches/groups/group-006030-054dac8a6db5_research.md`

## `sources/llvm-project/clang/test/Sema/2007-10-01-BuildArrayRef.c`
Purpose: regression test that array subscripting through `const` pointers yields read-only lvalues and rejects assignment. Important symbols are `arr[0] = 1` and `fp[0].bar = 1`, both expected errors. Integration role: Sema lvalue/qualification correctness. Study note: simple but it covers both scalar and struct-member array-reference paths.
