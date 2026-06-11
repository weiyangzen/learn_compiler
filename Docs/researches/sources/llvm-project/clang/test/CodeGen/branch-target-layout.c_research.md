# Research: sources/llvm-project/clang/test/CodeGen/branch-target-layout.c

Source group: `group-005754-a6cbbe5a48c7`
Grouped report: `Docs/researches/groups/group-005754-a6cbbe5a48c7_research.md`

## `sources/llvm-project/clang/test/CodeGen/branch-target-layout.c`
Purpose: checks that emitted IR basic-block order preserves source-order bias for backend layout, independent of branch inversion. `test1` and `test2` verify the call order in IR corresponds to the lexical then/else/callc flow. Integration role: stabilizes frontend block emission order as a hint to later code layout. Risk/study note: comments explicitly note branch label order is not the point.
