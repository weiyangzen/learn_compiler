# Research: sources/llvm-project/clang/test/OpenMP/target_parallel_default_messages.cpp

Source group: `group-005932-d6c141bab028`
Grouped report: `Docs/researches/groups/group-005932-d6c141bab028_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_parallel_default_messages.cpp`
- Purpose: semantic diagnostics test for the `default(...)` clause on `target parallel`.
- Important symbols/configuration: compiled under plain OpenMP, `-fopenmp-simd`, and OpenMP 5.0 with `OMP50`; exercises malformed syntax, duplicate clauses, unsupported values, and `default(none)` data-sharing enforcement.
- Dependencies: only parser/sema behavior is under test; uses `expected-error`, `expected-note`, and `expected-warning` annotations plus a nested `target parallel` + `parallel` case to confirm attribute propagation.
- Integration role: ensures `target parallel` accepts only the clause set/version gates Clang intends, and that `default(none)` forces explicit sharing on captured vars like `argc`.
- Risks/study notes: small but version-sensitive; notable nuance is that `default(firstprivate)` and `default(private)` are rejected for OpenMP 5.0 here, documenting a 5.1 gate.
