# Research: sources/llvm-project/clang/test/Driver/Inputs/CUDA-new/usr/local/cuda/include/cuda.h

Source group: `group-005803-e46718fd265c`
Grouped report: `Docs/researches/groups/group-005803-e46718fd265c_research.md`

## `sources/llvm-project/clang/test/Driver/Inputs/CUDA-new/usr/local/cuda/include/cuda.h`
Purpose: placeholder header for CUDA toolkit version detection tests. Important symbol is `#define CUDA_VERSION 99010`; integration is entirely via driver-side filesystem probing. Risk/study: the exact number encodes a synthetic “new” toolkit and is not meant as a real API surface.
