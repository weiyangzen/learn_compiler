# Research: sources/llvm-project/clang/test/CodeGen/SystemZ/vec-abi-gnuattr-15.c

Source group: `group-005720-bd48c862d319`
Grouped report: `Docs/researches/groups/group-005720-bd48c862d319_research.md`

## `sources/llvm-project/clang/test/CodeGen/SystemZ/vec-abi-gnuattr-15.c`
- Purpose: positive test for a globally visible function definition taking a vector argument.
- Important symbols/config: `fun(v4i32 Arg, v4i32 *Dst)` stores the argument; module flag must be present.
- Dependencies/integration: simplest direct-definition case, serving as core positive signal.
- Risks/study notes: baseline exported-function case; useful anchor when debugging broader flag emission logic.
