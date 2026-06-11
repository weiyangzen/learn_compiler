# Research: sources/llvm-project/clang/test/Driver/Inputs/CUDA_111/usr/local/cuda/include/cuda.h

Source group: `group-005803-e46718fd265c`
Grouped report: `Docs/researches/groups/group-005803-e46718fd265c_research.md`

## `sources/llvm-project/clang/test/Driver/Inputs/CUDA_111/usr/local/cuda/include/cuda.h`
Purpose: version-detection fixture for CUDA 11.1. Only meaningful symbol is `CUDA_VERSION 11010`; dependencies are driver tests that scan fake CUDA installations. Risk/study: keep numeric encoding aligned with NVIDIA’s version macro scheme.
