# Research: sources/llvm-project/clang/test/CodeGen/SystemZ/vec-abi-gnuattr-17.c

Source group: `group-005720-bd48c862d319`
Grouped report: `Docs/researches/groups/group-005720-bd48c862d319_research.md`

## `sources/llvm-project/clang/test/CodeGen/SystemZ/vec-abi-gnuattr-17.c`
- Purpose: positive test that a globally visible vector variable alone exposes the vector ABI.
- Important symbols/config: `v4i32 Var;` with module-flag check only.
- Dependencies/integration: shows detection is not limited to functions; global data types matter too.
- Risks/study notes: broadens ABI exposure concept to externally visible object layout/storage.
