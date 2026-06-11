# Research: sources/llvm-project/clang/test/OpenMP/target_teams_ast_print.cpp

Source group: `group-005942-9f88d4a4b4fb`
Grouped report: `Docs/researches/groups/group-005942-9f88d4a4b4fb_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_teams_ast_print.cpp`
Purpose: AST-print roundtrip test for `#pragma omp target teams` and related clauses, including template instantiations and `threadprivate` printing.

Important symbols/configuration:
- `// RUN:` uses `-ast-print` under both `-fopenmp` and `-fopenmp-simd`, with PCH replay.
- Template `S<T>` checks printed `threadprivate(S::TS)` in primary and specialized templates.
- Template function `tmain<T, C>` exercises printing of:
  - bare `target teams`
  - `default(none)`, `private`, `firstprivate`, `shared`
  - `reduction(+:...)`, `reduction(max:...)`
  - `num_teams(C)`, `thread_limit(d * C)`
  - `allocate(argv)`
  - `allocate(my_allocator: f)` with `uses_allocators(my_allocator(traits))`
  - vendor extension `ompx_bare` with 3-argument `num_teams` and `thread_limit`
- `CHECK` blocks confirm both generic template form and instantiated specializations.

Dependencies/integration role:
- Validates AST pretty-printing stability for OpenMP clauses, template substitution, and directive formatting.
- Important for tooling, reproducers, and roundtrip fidelity rather than runtime semantics.

Risks:
- Formatting-sensitive: spaces, commas, and specialization spelling are all asserted.
- Vendor-extension printing (`ompx_bare`) can be especially brittle if pretty-printer style changes.

Study notes:
- Useful reference for how Clang normalizes printed OpenMP syntax, e.g. spacing in `reduction(^: e,f)` vs `reduction(&&: g)`.
- The file demonstrates that AST printing substitutes non-type template arguments (`C`, `5`, `1`) directly into printed clauses.
