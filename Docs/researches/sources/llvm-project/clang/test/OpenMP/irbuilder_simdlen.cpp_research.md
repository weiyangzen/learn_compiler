# Research: sources/llvm-project/clang/test/OpenMP/irbuilder_simdlen.cpp

Source group: `group-005877-778558911cdd`
Grouped report: `Docs/researches/groups/group-005877-778558911cdd_research.md`

## `sources/llvm-project/clang/test/OpenMP/irbuilder_simdlen.cpp`
- Purpose: checks `#pragma omp simd simdlen(3)` lowering and confirms the following plain `simd` loop keeps default vectorization metadata.
- Important symbols/config: `simple`, `S`, `P`; OpenMP 4.5 mode; key expectation is `!llvm.loop.vectorize.width, i32 3` attached only to the first OpenMP loop.
- Integration/risk/study notes: depends on IRBuilder, LLVM loop metadata, and generated capture helpers; main risk is losing the explicit SIMD width or leaking it to unrelated loops.
