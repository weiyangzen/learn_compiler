# Research: sources/llvm-project/clang/test/OpenMP/master_taskloop_simd_firstprivate_codegen.cpp

Source group: `group-005880-bfcd4f7292d4`
Grouped report: `Docs/researches/groups/group-005880-bfcd4f7292d4_research.md`

## `sources/llvm-project/clang/test/OpenMP/master_taskloop_simd_firstprivate_codegen.cpp`
- Purpose: LLVM IR lowering test for `master taskloop simd firstprivate(...)`, with ordinary C++, lambdas, blocks, templates, PCH, and array/VLA operands.
- Important symbols/configuration: FileCheck asserts capture structs for originals, private storage initialization by copy construction or memcpy, private mapping callbacks, task duplication callbacks, destructor emission, and lambda/block handling for `g` and `sivar`; `SIMD-ONLY0-NOT` again ensures no task runtime under `-fopenmp-simd`.
- Dependencies/integration role: validates firstprivate lowering for taskloop-simd, especially copy semantics for class arrays and aligned scalars. Study notes/risk: this file is a strong regression net for constructor selection, captured-shared layout, and per-task private initialization ordering.
