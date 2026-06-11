# Research: sources/llvm-project/clang/test/OpenMP/masked_taskloop_simd_in_reduction_messages.cpp

Source group: `group-005878-ab94ddef3b78`
Grouped report: `Docs/researches/groups/group-005878-ab94ddef3b78_research.md`

## `sources/llvm-project/clang/test/OpenMP/masked_taskloop_simd_in_reduction_messages.cpp`
Versioned sema matrix for `in_reduction` on `masked taskloop simd`. It reuses most of the non-SIMD reduction scenarios but confirms they still apply when SIMD is combined: taskgroup pairing, deprecated `-`, user-defined reductions, type/operator checks, threadprivate/shared restrictions, same-object rules, and allocator warnings. Study note: this is a good file for comparing which reduction rules are task-related versus which remain identical after adding `simd`.
