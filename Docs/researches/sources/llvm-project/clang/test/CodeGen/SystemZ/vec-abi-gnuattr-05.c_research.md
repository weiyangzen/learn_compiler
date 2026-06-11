# Research: sources/llvm-project/clang/test/CodeGen/SystemZ/vec-abi-gnuattr-05.c

Source group: `group-005720-bd48c862d319`
Grouped report: `Docs/researches/groups/group-005720-bd48c862d319_research.md`

## `sources/llvm-project/clang/test/CodeGen/SystemZ/vec-abi-gnuattr-05.c`
- Purpose: same pattern as `04`, but for vector return values through a global function pointer.
- Important symbols/config: global `v4i32 (*bar)(int);`, local `foo()` indexes returned vector, exported `fun()`.
- Dependencies/integration: requires type-walking through pointer-to-function return types.
- Risks/study notes: ensures return-type exposure is tracked through indirection, not just parameter lists.
