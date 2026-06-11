# Research: sources/llvm-project/clang/test/OpenMP/parallel_for_simd_reduction_messages.cpp

Source group: `group-005896-29b371248849`
Grouped report: `Docs/researches/groups/group-005896-29b371248849_research.md`

## `sources/llvm-project/clang/test/OpenMP/parallel_for_simd_reduction_messages.cpp`
- Purpose: large semantic test matrix for `reduction(...)` on `parallel for simd`, across OpenMP 4.5/5.0/5.2/6.0 and multiple C++ standards.
- Important symbols: `xxx`, `foobar`, classes `S2`-`S6`, globals `b/c/h/k/o`, template `tmain<T>`, threadprivate `B::x`, and `main` cover built-in and user-defined operator legality, incomplete/const/shared/threadprivate objects, references that do not identify the same object in all threads, deprecated `-` reductions, and `task` modifier rejection.
- Configuration: extensive RUN matrix over spec versions and language modes; expected diagnostics differ notably in OMP 6.0 where `-` is removed from the built-in operator list.
- Dependencies/integration: stresses reduction identifier parsing, type/operator lookup, special member access, version gating, and object-identity analysis for references/aliases.
- Risks: one of the most semantically dense tests here; any change to reduction operator support, overload resolution, or wording will produce wide fallout.
- Study notes: strong reference for reduction legality rules and for version drift: deprecated `-` in OMP 5.2, removed from built-in set in OMP 6.0 diagnostics.
