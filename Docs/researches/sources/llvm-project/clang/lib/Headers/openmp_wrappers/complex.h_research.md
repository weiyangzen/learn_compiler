# Research: sources/llvm-project/clang/lib/Headers/openmp_wrappers/complex.h

Source group: `group-004939-8b3a48c01af8`
Grouped report: `Docs/researches/groups/group-004939-8b3a48c01af8_research.md`

## `sources/llvm-project/clang/lib/Headers/openmp_wrappers/complex.h`
Purpose: OpenMP wrapper around `<complex.h>` that injects device complex builtins before forwarding to the host header. Important configuration is `_OPENMP` enforcement plus target macros `__NVPTX__`, `__AMDGCN__`, `__SPIRV__`, each mapped to a temporary `__OPENMP_*` define before including `__clang_cuda_complex_builtins.h`; it also pulls in `<math.h>` first because those builtins depend on scalar math declarations. Integration role is a header overlay for offload compilation, with the notable structure that `#include_next <complex.h>` happens after the wrapper guard so the system header is always chained in. Risk/study note: AMDGCN and SPIR-V currently reuse the CUDA-named builtin header, so target specialization is mostly macro-driven.
