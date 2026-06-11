# Research: sources/llvm-project/clang/test/OpenMP/distribute_parallel_for_simd_lastprivate_messages.cpp

Source group: `group-005861-dc2f994c1298`
Grouped report: `Docs/researches/groups/group-005861-dc2f994c1298_research.md`

## `sources/llvm-project/clang/test/OpenMP/distribute_parallel_for_simd_lastprivate_messages.cpp`
Purpose: negative/edge semantic test for `#pragma omp distribute parallel for simd lastprivate(...)` in C++, covering both parser errors and object-type restrictions. The `RUN:` matrix checks full OpenMP and `-fopenmp-simd`, with version-split expectations for 4.5 vs 5.0 (`omp45`/`omp50`).

Important symbols/configuration: helper types `S1`..`S6` are deliberately shaped to trigger specific diagnostics: incomplete type (`S1`), static/shared member and const member (`S2`), private assignment (`S3`), private default constructors (`S4`/`S5`/`S6`), and `threadprivate` globals `h` and `A::x`. `foomain<I,C>` and `main` duplicate checks in templated and non-templated contexts, including instantiation notes. The file also exercises parser recovery around malformed `lastprivate(...)`, malformed `allocate(...)`, and the OpenMP 4.5 rule that the loop iteration variable is predetermined `linear`, not `lastprivate`.

Dependencies/integration role: depends on Clang’s `-verify` harness and OpenMP clause semantic analysis, especially data-sharing classification, const/mutable handling, reference variables (`j`), namespace aliases (`B::x`), and interaction between `lastprivate`, `private`, and `firstprivate`. It is a front-end regression test; there is no runtime behavior.

Risks/study notes: many cases differ only by one property, so edits in OpenMP data-sharing rules can silently invalidate expected diagnostics across several fixtures. The most valuable study anchors are: incomplete vs const-qualified objects, constructor/assignment accessibility requirements for privatization, and version-gated handling of loop counters on `distribute parallel for simd`.
