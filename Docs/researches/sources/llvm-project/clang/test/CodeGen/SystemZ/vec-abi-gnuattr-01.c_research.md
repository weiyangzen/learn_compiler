# Research: sources/llvm-project/clang/test/CodeGen/SystemZ/vec-abi-gnuattr-01.c

Source group: `group-005720-bd48c862d319`
Grouped report: `Docs/researches/groups/group-005720-bd48c862d319_research.md`

## `sources/llvm-project/clang/test/CodeGen/SystemZ/vec-abi-gnuattr-01.c`
- Purpose: positive test that an external function returning a vector also exposes the visible vector ABI.
- Important symbols/config: external `v4i32 bar(void);`, `foo(v4i32 *Dst)` stores the returned vector; checks only for the module flag.
- Dependencies/integration: narrower than `00`, isolating vector return-value exposure rather than argument passing.
- Risks/study notes: useful to distinguish call-result ABI exposure from argument exposure; if only parameter scanning were implemented, this would regress.
