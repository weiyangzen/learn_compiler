# Research: sources/llvm-project/clang/test/OpenMP/parallel_masked_taskloop_firstprivate_messages.cpp

Source group: `group-005897-d6dd242b206a`
Grouped report: `Docs/researches/groups/group-005897-d6dd242b206a_research.md`

## `sources/llvm-project/clang/test/OpenMP/parallel_masked_taskloop_firstprivate_messages.cpp`
Purpose: `firstprivate` diagnostics for `parallel masked taskloop`, including parser errors, incomplete types, copy-ctor accessibility, threadprivate exclusion, array/object cases, allocator warnings for `omp_thread_mem_alloc`, and conflicts with loop iteration variables or enclosing `parallel reduction`. Important symbols are `S1`-`S6`, static allocator handles, and both template and non-template paths. Integration role: validates task-based firstprivate semantics, which are stricter than plain `parallel masked`; risk is subtle interplay between task and parallel data-sharing rules.
