# Research: sources/llvm-project/clang/test/OpenMP/for_simd_firstprivate_messages.cpp

Source group: `group-005872-e7e3e4943a18`
Grouped report: `Docs/researches/groups/group-005872-e7e3e4943a18_research.md`

## `sources/llvm-project/clang/test/OpenMP/for_simd_firstprivate_messages.cpp`
Purpose: negative and boundary diagnostics for `firstprivate` on `omp for simd`.

Important symbols/configuration: `foomain<I,C>` and `main` exercise parsing, invalid expressions, incomplete types, threadprivate variables, constructors/copyability, shared/private/reduction data-sharing conflicts, and legal cases like arrays, statics, globals, and copyable class instances. `S1`..`S6` are crafted to trigger constructor accessibility and copy semantics.

Dependencies: OpenMP data-sharing analysis, C++ copy construction/access control, threadprivate handling, and parser recovery. Some malformed `allocate(...)` tails intentionally test clause interaction resilience.

Integration role: validates that `firstprivate` requires shared source objects, performs copy construction, rejects threadprivate variables and non-variable expressions, and diagnoses conflicts with loop-variable predetermined `linear` status or enclosing `private`/`reduction` data-sharing.

Risks: constructor-access diagnostics are sensitive to how copies are modeled internally. Multiple clause interactions on the same pragma can shift which error appears first.

Study notes: distinguish “copy is impossible” from “data-sharing is illegal.” The former comes from inaccessible or missing constructors; the latter from sharedness rules or loop iteration variable restrictions.
