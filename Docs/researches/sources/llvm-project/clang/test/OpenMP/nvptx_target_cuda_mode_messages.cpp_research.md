# Research: sources/llvm-project/clang/test/OpenMP/nvptx_target_cuda_mode_messages.cpp

Source group: `group-005884-a18c01885207`
Grouped report: `Docs/researches/groups/group-005884-a18c01885207_research.md`

## `sources/llvm-project/clang/test/OpenMP/nvptx_target_cuda_mode_messages.cpp`
Purpose: diagnostic test for `-fopenmp-cuda-mode`, where certain target-region locals/captures behave as thread-local/threadprivate and therefore cannot be used in `shared` or `private` clauses of nested `parallel` regions.

Important symbols/configuration: `TT`, `foo`, `fstatic`, `S1::r1`, `bar`, and multiple `expected-note`/`expected-error` annotations attached to variables `a`, `b`, `c`, `aa`, `e`, and `i`. The compile uses device mode with `-fopenmp-cuda-mode`. Integration role: validates semantic restrictions specific to CUDA-mode lowering rather than generic OpenMP offload. Risks/study notes: this file is about clause legality, not generated IR. It is a good map of which values are considered thread-local inside target regions in CUDA mode.
