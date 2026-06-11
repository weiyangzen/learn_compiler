# Research: sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_default_messages.cpp

Source group: `group-005949-8c9c21cb8e68`
Grouped report: `Docs/researches/groups/group-005949-8c9c21cb8e68_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_default_messages.cpp`
- Purpose: diagnostic coverage for the `default` clause on this combined target directive.
- Important symbols/configuration: local `argc`, `foo()`, static globals `x` and namespace-local `y`; `OMP50` gates version-specific tests under `-fopenmp-version=50`.
- Dependencies: Clang `-verify`, `-fopenmp` and `-fopenmp-simd`, plus OpenMP version selection.
- Integration role: checks syntax, duplicate `default` clauses, invalid identifiers in the clause, `default(none)` capture enforcement, and version gating for `default(firstprivate)` / `default(private)`.
- Risks: version-sensitive wording is the main brittleness. Coverage is intentionally narrow and only exercises simple loop bodies.
- Study notes: `default(none)` is the key semantic case here; the later `OMP50` block is specifically about rejecting clauses recognized by newer specs when compiling as 5.0.
