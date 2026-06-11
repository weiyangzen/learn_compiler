# Research: sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_messages.cpp

Source group: `group-005952-3c5e30969205`
Grouped report: `Docs/researches/groups/group-005952-3c5e30969205_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_messages.cpp`
Purpose: general diagnostic test for directive placement, unsupported clauses, control-flow restrictions, extra trailing tokens, `default(none)` data-sharing enforcement, and versioned `order(...)` handling.

Important symbols/configuration:
- `RUN:` lines split expectations across `omp45`, `omp50`, and `omp51`, again under both `-fopenmp` and `-fopenmp-simd`.
- `xxx()` supplies an uninitialized-use warning inside the region.
- `pvt` plus `#pragma omp threadprivate(pvt)` is used to reject `copyin` on this directive.
- `main()` exercises invalid standalone directive placement, ignored extra tokens, unsupported clauses like `linear`/`copyin`, invalid `goto`/`break`/`return`, and `default(none)` requiring explicit data-sharing attributes.
- `test_ordered()` locks down rejection or grammar of `ordered` and `order(concurrent)` across OpenMP versions.

Dependencies/integration role:
- Depends on directive parser, region nesting/control-flow analysis, data-sharing analysis, and clause availability tables keyed by OpenMP version.
- Acts as broad front-end coverage for the directive before more specialized clause-specific tests run.

Risks:
- Many assertions are about exact diagnostics for malformed pragmas, so parser recovery changes can shift emitted warnings/errors.
- The version split for `order(...)` is easy to regress because 4.5 rejects the clause entirely while newer modes validate its subgrammar.
- The test intentionally checks label/goto behavior around outlined regions; changes to scope modeling can affect these diagnostics.

Study notes:
- This file is the “baseline legality” companion to the more focused `lastprivate`, `loop`, and `map` tests.
- The extra-token cases show Clang’s permissive pragma token recovery, while the later control-flow cases show where it becomes strict once a valid OpenMP region is formed.
