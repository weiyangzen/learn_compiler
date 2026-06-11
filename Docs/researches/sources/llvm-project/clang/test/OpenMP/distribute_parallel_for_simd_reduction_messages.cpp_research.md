# Research: sources/llvm-project/clang/test/OpenMP/distribute_parallel_for_simd_reduction_messages.cpp

Source group: `group-005863-e8440cdcb045`
Grouped report: `Docs/researches/groups/group-005863-e8440cdcb045_research.md`

## `sources/llvm-project/clang/test/OpenMP/distribute_parallel_for_simd_reduction_messages.cpp`
- Purpose: broad negative/edge-case coverage for `reduction(...)` on `distribute parallel for simd`, across OpenMP 4.5, 5.0, 5.2, and 6.0, plus multiple C++ language modes.
- Important configuration: large `-verify` matrix checks version-specific diagnostics, including `-` reduction deprecation in 5.2 and removal from the built-in identifier list in 6.0; `-Wno-openmp-mapping` suppresses unrelated target mapping noise.
- Important symbols: helper types `S1`-`S6`, globals `a/b/ba/c/ca/f/o/h/k`, namespace alias `B::x`, `threadprivate(h)`, `tmain<T>`, `xxx`, and `foobar(int &ref)`.
- Coverage: malformed syntax, invalid identifiers, missing `:`, invalid reduction list items, incomplete types, const-qualified data, private operators/constructors, threadprivate/shared restrictions, duplicate appearances, reference aliasing that does not name the same object in all threads, and invalid overloaded assignment for reduction temporaries.
- Integration role: stress-tests Sema’s reduction rules on combined target offload/worksharing/simd directives, not just parser acceptance. It also checks that valid reference reductions like `reduction(+:ref)` are accepted.
- Risks: this file is tightly coupled to exact diagnostic counts, note locations, overload resolution text, and OpenMP-version feature tables. Small semantic changes in reduction lowering or operator eligibility will cascade here.
- Study notes: good reference for how Clang models “same object in all threads”, how threadprivate/shared storage classes block reduction use, and how OpenMP spec evolution is reflected in diagnostics.
