# Research: sources/llvm-project/clang/test/OpenMP/unroll_codegen_full.cpp

Source group: `group-006017-1da0ca39465b`
Grouped report: `Docs/researches/groups/group-006017-1da0ca39465b_research.md`

## `sources/llvm-project/clang/test/OpenMP/unroll_codegen_full.cpp`
- Purpose: IR test for `#pragma omp unroll full` on a simple constant-bounds loop.
- Important symbols/configuration: the generated loop body is unchanged structurally, but metadata must include `!"llvm.loop.unroll.full"` alongside `mustprogress`.
- Integration role: confirms that full unroll is expressed as loop metadata at this stage, leaving the actual unroll decision to later LLVM passes; risk is metadata omission/regression. Study note: this is the simplest reference file for mapping unroll pragma flavor to LLVM loop metadata.
