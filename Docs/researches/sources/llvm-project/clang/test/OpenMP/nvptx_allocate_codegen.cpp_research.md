# Research: sources/llvm-project/clang/test/OpenMP/nvptx_allocate_codegen.cpp

Source group: `group-005883-da2082a7ce32`
Grouped report: `Docs/researches/groups/group-005883-da2082a7ce32_research.md`

## `sources/llvm-project/clang/test/OpenMP/nvptx_allocate_codegen.cpp`
- Purpose: device-side OpenMP `allocate` codegen test for NVPTX, covering globals, static data members, templates, namespace vars, locals, and `parallel allocate(...)` clauses.
- Important symbols/configuration: `omp_*_mem_alloc` handles, `St1::b`, templated `ST<T>::m`, `foo<int>()`, `bar()`, and the `#pragma omp allocate` annotations. RUN lines build host BC first, then emit NVPTX LLVM IR with `-fopenmp-is-target-device` and check `CHECK1`.
- Dependencies/integration: assertions rely on OpenMP runtime entry points such as `__kmpc_parallel_60`, `__kmpc_get_shared_variables`, and NVPTX addrspace use (`addrspace(3)` for `bar_b`). The test ties host/device compilation via `-fopenmp-host-ir-file-path`.
- Risks/study notes: this is a brittle IR-shape test; storage placement is inferred from exact globals like `@v`, `@b1`, `@_ZZ4mainE1a`, and wrapper/outlining structure. Good study target for how allocator clauses lower differently for locals, statics, and parallel-private variables on NVPTX.
