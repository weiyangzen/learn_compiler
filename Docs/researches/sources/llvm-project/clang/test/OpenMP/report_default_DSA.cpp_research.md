# Research: sources/llvm-project/clang/test/OpenMP/report_default_DSA.cpp

Source group: `group-005909-fd2c2f8280d0`
Grouped report: `Docs/researches/groups/group-005909-fd2c2f8280d0_research.md`

## `sources/llvm-project/clang/test/OpenMP/report_default_DSA.cpp`
- Purpose: diagnostic test for `default(none)` data-sharing analysis on `target teams distribute parallel for`.
- Important configuration: run under both full OpenMP and `-fopenmp-simd`, with and without explicit `-fopenmp-version=45`.
- Important symbols: single function `foo(int x, int n)` with VLA `double vec[n]`, outer serial loop variable `iter`, and inner OpenMP loop.
- Dependencies: depends on Sema OpenMP data-sharing analysis, especially explicit attribute requirements under `default(none)`.
- Integration role: checks that `n`, `iter`, `vec`, and `x` all require explicit data-sharing specification even though `vec` also appears in a `map(from: vec[0:n])` clause.
- Risks covered: compiler accidentally treating mapped variables, enclosing-loop variables, or captured parameters as implicitly shared/private under `default(none)`.
- Study notes: this is purely a front-end semantic test; there are no IR checks. The note count on the directive is part of the contract because each missing variable diagnosis points back to the `default(none)` site.
