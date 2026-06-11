# Research: sources/llvm-project/clang/test/OpenMP/parallel_masked_taskloop_simd_reduction_messages.cpp

Source group: `group-005898-8b8437db78ed`
Grouped report: `Docs/researches/groups/group-005898-8b8437db78ed_research.md`

## `sources/llvm-project/clang/test/OpenMP/parallel_masked_taskloop_simd_reduction_messages.cpp`
- Purpose: very broad reduction-clause diagnostics for taskloop+simd composite semantics across OpenMP 4.5/5.1/5.2/6.0.
- Important symbols: allocator handles, `foobar(int&)`, classes `S1`-`S7`, globals `h/k/o`, template `tmain<T>`, namespace `A::x`, and static `m`.
- Configuration: many `RUN:` variants by language standard and OpenMP version; verify prefixes distinguish changed reduction-identifier rules and deprecation of `-` reductions.
- Dependencies/integration: covers parser syntax, builtin reduction identifiers, user-type operator requirements, const/threadprivate/shared restrictions, addressability, reference aliasing across threads, duplicate reduction items, `task` modifier legality, and `nogroup` incompatibility.
- Risks: one of the most brittle files here because it encodes versioned diagnostic text and overloaded-operator note stacks.
- Study notes: this file is effectively the Sema rulebook for reductions on `parallel masked taskloop simd`, especially where task-based and simd-based constraints intersect.
