# Research: sources/llvm-project/clang/test/OpenMP/target_default_ast.cpp

Source group: `group-005920-5abaedc9621c`
Grouped report: `Docs/researches/groups/group-005920-5abaedc9621c_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_default_ast.cpp`
Purpose: AST-print and AST-dump coverage for OpenMP 6.0 `default(...)` on `target` and `target data`, including propagation into combined/nested target constructs.

Important symbols/configuration:
- `foo()` checks `#pragma omp target default(firstprivate)` and its implicit `OMPFirstprivateClause` on `a`.
- `fun()` checks `#pragma omp target data default(firstprivate) map(a)` and implicit firstprivate capture of `x`.
- `bar()` checks `target default(firstprivate)` followed by nested `teams` and `teams distribute parallel for simd`, expecting implicit firstprivate handling of `j`, `nn`, and `i`.
- RUN lines cover `-ast-print`, `-ast-dump`, and PCH replay.

Dependencies/integration:
- Frontend-only AST coverage; no runtime/codegen checks.
- Confirms semantic construction of implicit clauses produced by `default(firstprivate)`.

Risks:
- AST dump structure is verbose and can shift with AST implementation changes.
- The test only shows cases for `firstprivate`, not the full `default` option matrix.

Study notes:
- Useful as a semantic reference for how `default(firstprivate)` on `target` becomes implicit `OMPFirstprivateClause` nodes over otherwise implicitly captured locals.
