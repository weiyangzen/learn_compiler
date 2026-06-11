# Research: sources/llvm-project/clang/test/OpenMP/irbuilder_unroll_full.c

Source group: `group-005877-778558911cdd`
Grouped report: `Docs/researches/groups/group-005877-778558911cdd_research.md`

## `sources/llvm-project/clang/test/OpenMP/irbuilder_unroll_full.c`
- Purpose: tests `#pragma omp unroll full` lowering through IRBuilder on a tiny fixed-trip loop.
- Important symbols/config: `unroll_full`, two generated capture helpers, and a standard logical-to-physical induction remap; no explicit unroll metadata is checked, only the transformed tiled OpenMP loop structure.
- Integration/risk/study notes: this is primarily a shape test for IRBuilder’s unroll transformation pipeline; risk is that “full” unroll semantics may regress without being caught if the control-flow shape still matches.
