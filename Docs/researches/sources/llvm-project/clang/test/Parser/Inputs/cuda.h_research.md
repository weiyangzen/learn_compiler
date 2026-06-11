# Research: sources/llvm-project/clang/test/Parser/Inputs/cuda.h

Source group: `group-006019-712e0a0755ad`
Grouped report: `Docs/researches/groups/group-006019-712e0a0755ad_research.md`

## `sources/llvm-project/clang/test/Parser/Inputs/cuda.h`
Purpose: minimal CUDA/HIP support header for parser tests. It defines target attributes, `dim3`, CUDA/HIP launch declarations, and host/device placement-new overloads, with `__HIP__` selecting the alternate API surface. Integration role is giving parser tests enough CUDA syntax context without pulling full SDK headers.
