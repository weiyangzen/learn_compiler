# Research: sources/llvm-project/clang/test/OpenMP/teams_distribute_simd_default_messages.cpp

Source group: `group-006008-048ab70e7f74`
Grouped report: `Docs/researches/groups/group-006008-048ab70e7f74_research.md`

## `sources/llvm-project/clang/test/OpenMP/teams_distribute_simd_default_messages.cpp`

- Purpose: diagnostics test for the `default(...)` clause on `#pragma omp teams distribute simd`, including valid keywords and data-sharing enforcement.
- Important symbols/config:
  - `foo()`, namespace-scope `static int y`, file-scope `static int x`, and `main(int argc, char **argv)`.
  - Only two run modes: `-fopenmp` and `-fopenmp-simd`, both with `-verify`.
- Dependencies visible in the file:
  - Clang OpenMP clause parsing for `default`.
  - Data-sharing diagnostics for `none`, `shared`, `private`, and `firstprivate`.
- Integration role:
  - Checks syntax failures: missing `(`, empty clause, missing `)`, invalid keyword, duplicate `default` clause.
  - Checks semantic enforcement that `default(none)`, `default(private)`, and `default(firstprivate)` require explicit data-sharing attributes for referenced variables like `argc`, `x`, and `y`.
  - Uses both automatic (`argc`) and static-storage (`x`, `y`) variables to ensure coverage across storage classes.
- Risks:
  - Like the collapse-messages test, it is tightly coupled to exact diagnostic text.
  - The distinction between accepted keywords and explicit-sharing follow-up errors is easy to regress if clause handling changes.
- Study notes:
  - This file is a compact reference for `default`-clause validation on combined OpenMP directives.
  - The `x`/`y` cases are useful because they show that static variables are still subject to explicit sharing diagnostics under the tested defaults.
