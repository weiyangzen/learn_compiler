# Research: sources/llvm-project/clang/test/OpenMP/requires_codegen.cpp

Source group: `group-005909-fd2c2f8280d0`
Grouped report: `Docs/researches/groups/group-005909-fd2c2f8280d0_research.md`

## `sources/llvm-project/clang/test/OpenMP/requires_codegen.cpp`
- Purpose: target-architecture diagnostic test for `#pragma omp requires unified_shared_memory`.
- Important configuration: host compile plus many NVPTX device compiles across `sm_20` through `sm_75`; low SM targets use `REGION_DEVICE` expecting errors, newer ones use `REGION_DEVICE_NO_ERR`.
- Important symbols: only conditional `#pragma omp requires unified_shared_memory`.
- Dependencies: target capability checks in Clang’s OpenMP offload path, specifically unified addressing support per CUDA SM version.
- Integration role: ensures the directive is accepted on host and on supported device architectures, and rejected with a precise message on unsupported NVPTX targets.
- Risks covered: stale capability tables, off-by-one architecture support boundaries, or lost diagnostics during host/device split compilation.
- Study notes: there is no executable code here; the test is purely about TU-level directive validation against the target triple/CPU.
