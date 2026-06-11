# Research: sources/llvm-project/clang/test/OpenMP/teams_distribute_parallel_for_simd_default_messages.cpp

Source group: `group-006000-9fd7368301ad`
Grouped report: `Docs/researches/groups/group-006000-9fd7368301ad_research.md`

## `sources/llvm-project/clang/test/OpenMP/teams_distribute_parallel_for_simd_default_messages.cpp`

- Purpose: diagnostics test for the `default(...)` clause on `teams distribute parallel for simd`, mainly around accepted keywords and data-sharing enforcement. It targets both OpenMP 5.0 and 5.1 behavior, with extra 5.1-only cases behind `OMP51`.
- Configuration surface:
  - RUN lines cover `-fopenmp` and `-fopenmp-simd`, with either `-DOMP51` or explicit `-fopenmp-version=50`.
  - Anonymous-namespace `y` and file-static `x` are included specifically to probe default data-sharing rules on globals/statics.
- Important symbols and cases:
  - `foo()` is a simple loop body placeholder.
  - `main()` enumerates malformed `default` clauses: missing `(`, empty arg list, missing `)`, duplicate clauses, and invalid identifiers like `x`.
  - `default(none)` verifies that `argc` must then be explicitly attributed.
  - Under `OMP51`, `default(firstprivate)` and `default(private)` verify that static/global variables `x` and `y` still require explicit data-sharing attributes.
- Dependencies/integration role:
  - Another `-verify`-style Sema test; it anchors accepted clause spellings (`none`, `shared`, `private`, `firstprivate`) and version-gated diagnostics.
  - Confirms the combined directive shares the same default-clause rules across full OpenMP and simd-only parsing.
- Risks:
  - Sensitive to OpenMP version gating and exact accepted keyword set.
  - Any change in how Clang classifies globals/statics for `default(private|firstprivate)` may require note/error updates.
- Study notes:
  - This file is useful for distinguishing grammar validation from actual data-sharing enforcement.
  - The `OMP51` guard signals that `private`/`firstprivate` as `default` values are version-dependent behavior being pinned here.
