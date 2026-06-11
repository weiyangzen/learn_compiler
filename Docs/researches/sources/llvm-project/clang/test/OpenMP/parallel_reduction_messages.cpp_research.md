# Research: sources/llvm-project/clang/test/OpenMP/parallel_reduction_messages.cpp

Source group: `group-005906-6913a923ac29`
Grouped report: `Docs/researches/groups/group-005906-6913a923ac29_research.md`

## `sources/llvm-project/clang/test/OpenMP/parallel_reduction_messages.cpp`
- Purpose: Broad negative semantic test matrix for C++ `parallel reduction` across OpenMP 4.5, 5.0, 5.2, and 6.0, plus `-fopenmp-simd`.
- Important symbols/configuration: Many helper types encode specific failure modes: forward-declared `S1`, private operators/constructors in `S2`/`S4`/`S5`, overload mismatch in `S6`, threadprivate globals `h`, `gptr`, namespace alias `B::x`, templated `tmain<T>` to force both `int` and `float` instantiations. Version-tagged expectations (`omp45`, `omp50`, `omp52`, `omp60`) capture spec drift such as deprecation/removal of `-` reduction and `task` modifier handling.
- Dependencies: Bound to Clang parser/Sema, C++ overload resolution/access control, `-Wuninitialized`, and OpenMP version gating. No runtime dependency.
- Integration role: Canonical diagnostic coverage for invalid reduction identifiers, illegal operands, const/shared/threadprivate misuse, references that do not denote a per-thread-stable object, duplicate clause entries, class-type reduction viability, and template-instantiated diagnostics.
- Risks: High maintenance surface because exact wording, note counts, and version-specific behavior are checked. Some cases depend on subtle C++ rules rather than OpenMP alone, so unrelated Sema changes can cause churn.
- Study notes: This is the main semantic map for `parallel reduction`. It shows how Clang merges general C++ typing/access diagnostics with OpenMP-specific constraints, and where OpenMP 6.0 diverges from older accepted operators/modifiers.
