# Research: sources/llvm-project/clang/test/Headers/Inputs/include/cuda.h

Source group: `group-005824-9066a5b0410c`
Grouped report: `Docs/researches/groups/group-005824-9066a5b0410c_research.md`

## `sources/llvm-project/clang/test/Headers/Inputs/include/cuda.h`
Purpose: substantial minimal CUDA header for tests. Important symbols include attribute macros (`__device__`, `__global__`, etc.), `dim3`, placement `new`, many vector types (`char1`, `uint3`, `float4`, etc.), texture/surface enums and types, and `texture<>`; integration is standing in for enough CUDA ABI/syntax surface to test Clang headers and wrappers, with risk that it must stay in sync with a parallel fixture noted in the comment.
