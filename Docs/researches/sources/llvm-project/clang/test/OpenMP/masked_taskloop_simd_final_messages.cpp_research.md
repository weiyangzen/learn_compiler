# Research: sources/llvm-project/clang/test/OpenMP/masked_taskloop_simd_final_messages.cpp

Source group: `group-005878-ab94ddef3b78`
Grouped report: `Docs/researches/groups/group-005878-ab94ddef3b78_research.md`

## `sources/llvm-project/clang/test/OpenMP/masked_taskloop_simd_final_messages.cpp`
Negative coverage for `final(...)` on `masked taskloop simd`, including syntax errors, duplicate clauses, bad value names, and normal scalar-expression acceptance. The `filter(tid)` case confirms clause ordering does not hide `final` parsing failures. This is another narrow sema guard with low algorithmic complexity but high regression value for combined-directive parsing.
