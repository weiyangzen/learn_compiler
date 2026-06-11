# Research: sources/llvm-project/clang/test/OpenMP/nvptx_target_parallel_codegen.cpp

Source group: `group-005884-a18c01885207`
Grouped report: `Docs/researches/groups/group-005884-a18c01885207_research.md`

## `sources/llvm-project/clang/test/OpenMP/nvptx_target_parallel_codegen.cpp`
Purpose: regression test for combined `target parallel` lowering in CUDA mode, including `if(target: ...)` and map clauses.

Important symbols/configuration: `ftemplate`, `bar`, `CHECK1`/`CHECK2`, `-fopenmp-cuda-mode`, and generated calls to `__kmpc_parallel_60` from inside device kernels. The checked kernels correspond to `map(tofrom: aa)` and `map(tofrom: a, aa, b)` cases; outlined bodies mutate mapped values directly. Integration role: validates that combined constructs bypass separate target+parallel orchestration and lower into a target kernel that immediately launches a device parallel region. Risks/study notes: only the second and third pragmas are checked; the `if(target: 0)` form is source coverage but not asserted in the excerpt. Useful comparison point against the non-combined tests.
