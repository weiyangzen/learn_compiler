# Research: sources/llvm-project/clang/test/OpenMP/amdgpu_threadprivate.cpp

Source group: `group-005842-0913062d15e2`
Grouped report: `Docs/researches/groups/group-005842-0913062d15e2_research.md`

## `sources/llvm-project/clang/test/OpenMP/amdgpu_threadprivate.cpp`
Purpose: ensures `#pragma omp threadprivate` on AMDGCN device emits the expected TLS symbol and accessor instead of crashing. Important symbols are `MyGlobVar` and synthesized `_ZTW9MyGlobVar()` calling `llvm.threadlocal.address.p1`; `main()` merely forces use. Dependencies are device TLS lowering, OpenMP threadprivate handling, and AMDGPU addrspace(1) globals. Risk/study note: this is mainly a stability/ABI-form test for thread-local accessors.
