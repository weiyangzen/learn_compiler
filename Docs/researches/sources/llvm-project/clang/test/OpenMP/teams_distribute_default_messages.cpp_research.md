# Research: sources/llvm-project/clang/test/OpenMP/teams_distribute_default_messages.cpp

Source group: `group-005987-c5eb3d786acf`
Grouped report: `Docs/researches/groups/group-005987-c5eb3d786acf_research.md`

## `sources/llvm-project/clang/test/OpenMP/teams_distribute_default_messages.cpp`
Purpose: Front-end diagnostics test for `default(...)` on `#pragma omp teams distribute`, including OpenMP 5.1-only `default(firstprivate)` and `default(private)` behavior.

Important symbols/configuration:
- `RUN:` lines split behavior between `-DOMP51` and `-fopenmp-version=50`, each under `-fopenmp` and `-fopenmp-simd`.
- Visible state used for data-sharing diagnostics:
  - `foo()` declaration,
  - anonymous-namespace `static int y`,
  - file-scope `static int x`,
  - local `argc` in `main`.
- The file tests:
  - missing `(` after `default`,
  - empty or malformed clauses,
  - duplicate `default` clauses,
  - invalid clause arguments such as `x`,
  - `default(none)` requiring explicit data-sharing attributes,
  - under `OMP51`, `default(firstprivate)` and `default(private)` still requiring explicit treatment of static/global variables `x` and `y`.

Dependencies/integration role:
- Depends on Clang OpenMP parser/semantics and version-gated feature handling for OpenMP 5.0 vs 5.1.
- Acts as a targeted semantic test for data-sharing rules on `teams distribute` specifically, rather than on generic parallel constructs.

Risks:
- Like other diagnostics tests, it is brittle to wording changes and to any adjustment in which variable is diagnosed first.
- The `OMP51` guard means behavior is intentionally split by OpenMP version; version-default changes elsewhere could alter expected outcomes.
- Static-storage variables (`x`, `y`) are the sensitive edge here because they exercise non-local data-sharing rules rather than simple local-variable capture.

Study notes:
- `default(none)` is the clearest baseline case: locals like `argc` must be explicitly attributed.
- The OpenMP 5.1 cases show that `default(firstprivate)`/`default(private)` do not silently solve sharing for visible static-duration globals in this construct.
- This file is a compact map of accepted `default` spellings for `teams distribute`: `none`, `shared`, `private`, `firstprivate`.
