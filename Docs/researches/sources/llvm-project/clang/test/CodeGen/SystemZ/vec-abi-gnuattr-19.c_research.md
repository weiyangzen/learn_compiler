# Research: sources/llvm-project/clang/test/CodeGen/SystemZ/vec-abi-gnuattr-19.c

Source group: `group-005720-bd48c862d319`
Grouped report: `Docs/researches/groups/group-005720-bd48c862d319_research.md`

## `sources/llvm-project/clang/test/CodeGen/SystemZ/vec-abi-gnuattr-19.c`
- Purpose: positive test for globally visible structs containing arrays of function pointers returning vectors.
- Important symbols/config: `struct S { int i; v4i32 (*funcptr[4])(int); }; struct S Arr[16];`.
- Dependencies/integration: one of the richest recursive cases: array -> struct -> array -> function pointer -> vector return.
- Risks/study notes: high-value regression test for type-recursion completeness.
