# Research: sources/llvm-project/clang/test/OpenMP/unroll_codegen_heuristic.cpp

Source group: `group-006017-1da0ca39465b`
Grouped report: `Docs/researches/groups/group-006017-1da0ca39465b_research.md`

## `sources/llvm-project/clang/test/OpenMP/unroll_codegen_heuristic.cpp`
- Purpose: IR regression for bare `#pragma omp unroll` on a runtime-bounds loop.
- Important symbols/configuration: the loop lowers normally and carries `!"llvm.loop.unroll.enable"` plus `mustprogress`, with no fixed count.
- Integration role: distinguishes heuristic unroll from `full` and `partial(N)` encodings; risk is conflating these modes in metadata generation. Study note: compare directly against `unroll_codegen_partial.cpp` and `unroll_codegen_factor.cpp` to see the three metadata strategies.
