# Research: sources/llvm-project/clang/test/OpenMP/teams_distribute_parallel_for_simd_num_teams_messages_attr.cpp

Source group: `group-006003-f7bf96d33c59`
Grouped report: `Docs/researches/groups/group-006003-f7bf96d33c59_research.md`

## `sources/llvm-project/clang/test/OpenMP/teams_distribute_parallel_for_simd_num_teams_messages_attr.cpp`
Purpose: attribute-syntax counterpart to the previous `num_teams` pragma test, verifying that `[[omp::sequence(...)]]` produces equivalent diagnostics for the same clause forms.

Important symbols/configuration:
- `RUN:` lines use `-fsyntax-only` with both `-fopenmp` and `-fopenmp-simd`.
- OpenMP directives are expressed as attributes: `[[omp::sequence(directive(target), directive(teams distribute parallel for simd ...))]]`.
- Coverage mirrors the pragma file: valid `num_teams(C)`, invalid `num_teams(T)`, missing/empty args, non-integral pointer ternary, duplicate clauses, incomplete `S1`, negative constant, accepted `-10u`, and floating literal rejection.
- `tmain<int, 10>(argc)` again triggers dependent-context checking.

Dependencies:
- Clang’s C++11 attribute parsing for OpenMP directive attributes plus the same OpenMP sema used by pragma syntax.

Integration role:
- Ensures feature parity between pragma-based and attribute-based OpenMP front-end paths for this clause family.

Risks:
- Since this intentionally mirrors the pragma test, divergence between files can hide missing coverage or create inconsistent expectations.
- Attribute parser recovery can differ subtly from pragma recovery; this file exists to catch exactly that.

Study notes:
- Best read side-by-side with the pragma variant: identical semantics, different frontend entry point.
- Confirms LLVM’s test strategy of duplicating clause diagnostics across both OpenMP syntaxes rather than assuming shared parser behavior is enough.
