# Research: sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_loop_messages.cpp

Source group: `group-005952-3c5e30969205`
Grouped report: `Docs/researches/groups/group-005952-3c5e30969205_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_loop_messages.cpp`
Purpose: diagnostic coverage for canonical loop form and control-flow rules of `target teams distribute parallel for`, with separate OpenMP 4.5 and 5.x expectations.

Important symbols/configuration:
- `RUN:` lines use `omp4` and `omp5` verify prefixes under both `-fopenmp` and `-fopenmp-simd`.
- `test_iteration_spaces()` drives most canonical-form checks: integral loop vars, invalid floating loop vars, bad init/condition/increment forms, step-sign analysis, `collapse(2)`, and restrictions on firstprivate/threadprivate iteration vars.
- Iterator coverage comes from `Iter0`, `Iter1`, `GoodIter`, custom `operator+/-`, and fake `std::iterator_traits`; this locks down random-access-iterator loop support and failure modes when iteration count cannot be computed.
- Template coverage comes from `TC<IT,ST>` and `dotest_gt`, ensuring dependent step values still undergo sign/canonical-form validation.
- Separate functions cover `break`, exceptions, `ordered`, `nowait`, and `firstprivate`/`lastprivate` conflicts.

Dependencies/integration role:
- Depends on OpenMP loop canonicalization in Sema, iterator arithmetic reasoning, template instantiation diagnostics, and exception/control-flow legality checks.
- This file is a front-end contract for which loop forms are accepted before any codegen or runtime lowering happens.

Risks:
- High coupling to exact canonical-form wording and OpenMP-version differences, especially the 4.5 vs 5.x acceptance of `!=` in loop conditions.
- Iterator tests are sensitive to overload resolution notes; unrelated C++ diagnostic changes can cascade here.
- Some “warning but continue” cases intentionally preserve legacy behavior rather than hard errors.

Study notes:
- Use this file to separate three layers of validation: syntactic canonical form, computable iteration space, and semantic legality inside the region.
- The step-sign diagnostics are especially important: Clang infers whether a loop must increase or decrease from the comparison operator and then validates the increment expression against that inference.
