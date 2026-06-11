# Research: sources/llvm-project/clang/test/OpenMP/teams_distribute_parallel_for_default_messages.cpp

Source group: `group-005992-a7ec404178b9`
Grouped report: `Docs/researches/groups/group-005992-a7ec404178b9_research.md`

## `sources/llvm-project/clang/test/OpenMP/teams_distribute_parallel_for_default_messages.cpp`
- Purpose: semantic/diagnostic coverage for the `default(...)` clause on `target teams distribute parallel for`, including OpenMP 5.0 vs 5.1 behavior.
- Configuration: run four ways: OpenMP 5.1 via `-DOMP51` under `-fopenmp` and `-fopenmp-simd`, plus OpenMP 5.0 via `-fopenmp-version=50` for both flags.
- Important symbols: file-scope `static int x`, anonymous-namespace `static int y`, `foo()`, and `main`; these test data-sharing diagnostics under `default(none)`, `default(firstprivate)`, and `default(private)`.
- Dependencies visible in source: pragma parser and data-sharing Sema only; no codegen checks. Conditional compilation distinguishes whether `firstprivate` and `private` are accepted `default` modes.
- Integration role: verifies parser recovery for malformed `default` clauses, duplicate-clause rejection, accepted enumerators (`none/shared/private/firstprivate`), and enforcement that variables must be explicitly annotated when `default` requests that behavior.
- Risks: test is version-sensitive by design; any standards-mode gating changes or wording updates for “explicitly specified data sharing attributes” will affect expectations.
- Study notes: `default(none)` is the baseline rule already familiar from other OpenMP directives, while the `OMP51` block specifically checks the newer acceptance and enforcement of `default(firstprivate)` and `default(private)` for this combined directive.
