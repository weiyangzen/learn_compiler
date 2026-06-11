# Research: sources/llvm-project/clang/test/OpenMP/parallel_masked_taskloop_simd_lastprivate_messages.cpp

Source group: `group-005898-8b8437db78ed`
Grouped report: `Docs/researches/groups/group-005898-8b8437db78ed_research.md`

## `sources/llvm-project/clang/test/OpenMP/parallel_masked_taskloop_simd_lastprivate_messages.cpp`
- Purpose: Sema regression coverage for `lastprivate` on the composite directive.
- Important symbols: allocator handles, classes `S1`-`S6`, `threadprivate` globals `h`/`A::x`, `foomain`, `bar`, and `main`.
- Configuration: includes `-fopenmp-version=45` and default runs for both OpenMP modes, so it spans older/newer semantics.
- Dependencies/integration: tests list parsing, incomplete types, const-qualified restrictions, mutable-field exception behavior, assignment/copy requirements, `threadprivate` rejection, and allocator warning interactions.
- Risks: depends on fine-grained const/mutability diagnostics and access-control notes; easy to break with wording or rule-order changes.
- Study notes: unlike `firstprivate`, `lastprivate` is especially sensitive to assignability and non-const destination semantics.
