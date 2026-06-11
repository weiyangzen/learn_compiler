# Research: sources/llvm-project/clang/test/CodeGen/SystemZ/vec-abi-gnuattr-07.c

Source group: `group-005720-bd48c862d319`
Grouped report: `Docs/researches/groups/group-005720-bd48c862d319_research.md`

## `sources/llvm-project/clang/test/CodeGen/SystemZ/vec-abi-gnuattr-07.c`
- Purpose: positive test for array-of-vector parameters.
- Important symbols/config: external `bar(v4i32 Arg[2]);`, local `Var[2]`, call in `foo()`.
- Dependencies/integration: requires decay/parameter-type handling to still notice embedded vector element types.
- Risks/study notes: catches shallow scanners that only inspect top-level parameter spellings.
