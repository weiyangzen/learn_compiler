# Research: sources/llvm-project/clang/test/OpenMP/unroll_codegen_partial.cpp

Source group: `group-006017-1da0ca39465b`
Grouped report: `Docs/researches/groups/group-006017-1da0ca39465b_research.md`

## `sources/llvm-project/clang/test/OpenMP/unroll_codegen_partial.cpp`
- Purpose: IR regression for standalone `#pragma omp unroll partial` on a plain loop.
- Important symbols/configuration: unlike heuristic/full modes, Clang expands the loop into chunked inner/outer IVs for implicit factor `2`; metadata carries `!"llvm.loop.unroll.enable"` on the inner loop.
- Integration role: captures the default partial-unroll lowering policy without OpenMP worksharing involvement; risk is off-by-one handling in the guard that limits the last chunk to the original trip count. Study note: this is the best minimal baseline before layering `omp for` or `parallel for` on top.
