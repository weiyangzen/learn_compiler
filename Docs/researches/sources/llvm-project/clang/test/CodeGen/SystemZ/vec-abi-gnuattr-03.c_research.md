# Research: sources/llvm-project/clang/test/CodeGen/SystemZ/vec-abi-gnuattr-03.c

Source group: `group-005720-bd48c862d319`
Grouped report: `Docs/researches/groups/group-005720-bd48c862d319_research.md`

## `sources/llvm-project/clang/test/CodeGen/SystemZ/vec-abi-gnuattr-03.c`
- Purpose: negative test that calling a local `static` function with vector argument does not by itself expose the ABI.
- Important symbols/config: `static void bar(v4i32 arg);`, `foo()` passes a vector local; `-Wno-undefined-internal` suppresses missing definition noise.
- Dependencies/integration: checks visibility analysis, not type support. The ABI marker should reflect externally visible interfaces only.
- Risks/study notes: important boundary case for whole-TU conservatism. Subsequent files show situations where static-only code still forces the flag when ABI can escape indirectly.
