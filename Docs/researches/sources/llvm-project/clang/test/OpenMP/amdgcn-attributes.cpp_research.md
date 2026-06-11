# Research: sources/llvm-project/clang/test/OpenMP/amdgcn-attributes.cpp

Source group: `group-005842-0913062d15e2`
Grouped report: `Docs/researches/groups/group-005842-0913062d15e2_research.md`

## `sources/llvm-project/clang/test/OpenMP/amdgcn-attributes.cpp`
Purpose: verifies emitted AMDGPU function attributes for OpenMP target kernels and device functions under different frontend flags. Important symbols are `func()` with `#pragma omp target teams thread_limit(42)` and helper `callable(int)`; checks compare default, `-target-cpu gfx900`, and `-mno-amdgpu-ieee` attribute bundles. Dependencies are host/device split compilation (`-fopenmp-targets=amdgcn-amd-amdhsa`), AMDGPU backend attributes, and OpenMP kernel outlining. Risk/study note: attribute drift is the main failure mode; thread-limit metadata and CPU/IEEE propagation are explicitly guarded.
