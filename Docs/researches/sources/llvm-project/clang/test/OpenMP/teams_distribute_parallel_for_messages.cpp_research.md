# Research: sources/llvm-project/clang/test/OpenMP/teams_distribute_parallel_for_messages.cpp

Source group: `group-005995-10f55ed527c9`
Grouped report: `Docs/researches/groups/group-005995-10f55ed527c9_research.md`

## `sources/llvm-project/clang/test/OpenMP/teams_distribute_parallel_for_messages.cpp`
- Purpose: general parser/semantic diagnostics for the directive itself, independent of specific clauses like `lastprivate` or `num_teams`.
- Configuration: `RUN:` lines split OpenMP 4.5, 5.0, and 5.1 behavior under both `-fopenmp` and `-fopenmp-simd`. The `omp50`/`omp51` labels are used mainly for `order(...)` clause evolution.
- Important symbols: uninitialized local `x` in `xxx`, threadprivate `pvt`, top-level invalid directive use, and multiple malformed directives inside `main()`. `test_ordered()` and `test_cancel()` isolate clause validity and cancellation behavior.
- Dependencies/integration: exercises Clang parser/Sema for directive placement, extra trailing tokens, unsupported clauses (`linear`, `ordered`, `copyin` on this combined construct), `default(none)` data-sharing enforcement, label/goto scoping across target regions, and version-sensitive `order(concurrent)` acceptance/rejection.
- Main expectations: standalone `#pragma omp teams distribute parallel for` outside a valid target-associated context is rejected; extra tokens only warn; body must be a loop; `break`/`return` out of the region are illegal; `default(none)` requires explicit sharing; duplicate `order` is rejected in 5.1; `copyin` and `ordered` are unexpected on this directive.
- Risks/study notes: several checks are wording-sensitive and also intentionally expose parser recovery behavior. This file is a good quick inventory of directive-level legality before looking at per-clause files.
