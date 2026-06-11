# Research: sources/llvm-project/clang/test/CodeGen/SystemZ/vec-abi-gnuattr-16.c

Source group: `group-005720-bd48c862d319`
Grouped report: `Docs/researches/groups/group-005720-bd48c862d319_research.md`

## `sources/llvm-project/clang/test/CodeGen/SystemZ/vec-abi-gnuattr-16.c`
- Purpose: positive test for a globally visible function returning a vector.
- Important symbols/config: `v4i32 fun(int v)` builds a splat-like vector and returns it.
- Dependencies/integration: complements `15` by checking return-type exposure in function definitions.
- Risks/study notes: return-value ABI classification is distinct from parameter classification; this keeps both covered.
