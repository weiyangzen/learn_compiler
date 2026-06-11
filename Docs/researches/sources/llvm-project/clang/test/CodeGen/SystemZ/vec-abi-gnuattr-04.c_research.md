# Research: sources/llvm-project/clang/test/CodeGen/SystemZ/vec-abi-gnuattr-04.c

Source group: `group-005720-bd48c862d319`
Grouped report: `Docs/researches/groups/group-005720-bd48c862d319_research.md`

## `sources/llvm-project/clang/test/CodeGen/SystemZ/vec-abi-gnuattr-04.c`
- Purpose: positive test for ABI exposure through a global function pointer used inside a `static` function.
- Important symbols/config: global `void (*bar)(v4i32 Arg);`, local `static void foo()`, exported `fun()` calls `foo()`.
- Dependencies/integration: exposure analysis must inspect global pointer types, not only direct function declarations/definitions.
- Risks/study notes: demonstrates conservative escape analysis: indirect calls through globals are externally ABI-relevant even when the immediate caller is internal.
