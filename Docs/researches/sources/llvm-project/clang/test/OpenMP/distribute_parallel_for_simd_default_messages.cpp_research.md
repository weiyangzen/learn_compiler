# Research: sources/llvm-project/clang/test/OpenMP/distribute_parallel_for_simd_default_messages.cpp

Source group: `group-005858-8a4829a3df9c`
Grouped report: `Docs/researches/groups/group-005858-8a4829a3df9c_research.md`

## `sources/llvm-project/clang/test/OpenMP/distribute_parallel_for_simd_default_messages.cpp`
Purpose: verifies parsing and semantics of the `default` clause on `#pragma omp distribute parallel for simd`, including OpenMP 5.0 vs 5.1 behavior. The file focuses on accepted keywords, duplicate clause rejection, and enforcement of explicit data-sharing attributes under `default(none)` and related enclosing contexts.

Important symbols/configuration: run lines explicitly vary `-fopenmp-version=50` and an `OMP51` macro path to cover newer `default(firstprivate)` and `default(private)` options. `x` and anonymous-namespace `y` are static globals used to show that OpenMP 5.1 defaults still require explicit sharing decisions in this directive context. `tmain<T,N>` and `main` both contain near-duplicate cases so the test covers template instantiation notes as well as ordinary function scope. The nested `#pragma omp parallel default(none)` around the target/teams/distribute directive checks interaction with an enclosing default-sharing region.

Dependencies: depends on version-gated OpenMP parsing in Clang, `-verify`, and data-sharing analysis across nested directives. `foo()` is only declared because runtime behavior is irrelevant.

Integration role: regression coverage for front-end enforcement of `default(...)` semantics on a combined directive, especially where OpenMP 5.1 extended accepted clause values but did not remove explicit-sharing requirements for referenced variables.

Risks: this file is sensitive to spec-interpretation changes in default data-sharing across combined/nested directives. Because it expects duplicate notes in template and non-template contexts, subtle changes in how Clang attributes a variable reference to an enclosing `default(none)` can break counts.

Study notes: the key behavior is that parsing acceptance and semantic usability are separate. For example, `default(shared)` may parse, but variables can still require explicit attributes because of an enclosing `parallel default(none)` or directive-specific rules.
