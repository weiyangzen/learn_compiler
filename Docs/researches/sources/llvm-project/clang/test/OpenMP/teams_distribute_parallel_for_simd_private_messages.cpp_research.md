# Research: sources/llvm-project/clang/test/OpenMP/teams_distribute_parallel_for_simd_private_messages.cpp

Source group: `group-006005-64dc2d82cb57`
Grouped report: `Docs/researches/groups/group-006005-64dc2d82cb57_research.md`

## `sources/llvm-project/clang/test/OpenMP/teams_distribute_parallel_for_simd_private_messages.cpp`
- Purpose: Frontend diagnostics test for invalid and valid `private(...)` usage on `teams distribute parallel for simd`, under both `-fopenmp` and `-fopenmp-simd`.
- Important symbols/configuration: forward-declared `S1`, mutable-field `S2`, const objects `b/c/d/f` and arrays `ba/ca/da`, classes `S4`/`S5` with inaccessible default constructors, threadprivate `h`, reference `j`, and multiple malformed pragma spellings. `expected-error`/`expected-note` annotations are the oracle.
- Dependencies: Clang semantic analysis for OpenMP clauses, C++ access control and type completeness rules, threadprivate tracking, and parser recovery for malformed clause syntax. `omp_default_mem_alloc` is used to exercise `allocate(...)` parsing around the same directive.
- Integration role: Ensures OpenMP clause checking rejects non-variables, incomplete types, illegal const objects, predetermined shared entities, threadprivate variables, conflicting data-sharing attributes, and constructor accessibility problems, while still accepting legal cases such as `private(ba)` and `private(j)`.
- Risks: Diagnostic text is intentionally pinned, so wording changes, note-source movement, or parser recovery adjustments can fail the test. Some cases also mix clause parsing and semantic validation, which makes failures noisier when earlier parser behavior shifts.
- Study notes: This file is best read as a rule matrix for `private`: arrays can be legal if not disqualified by constness, class types require usable default construction for privatization, `mutable` matters for const class objects, and references are accepted as privatizable names even though they need special lowering later.
