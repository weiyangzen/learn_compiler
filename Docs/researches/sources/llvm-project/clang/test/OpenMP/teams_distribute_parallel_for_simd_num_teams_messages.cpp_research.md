# Research: sources/llvm-project/clang/test/OpenMP/teams_distribute_parallel_for_simd_num_teams_messages.cpp

Source group: `group-006003-f7bf96d33c59`
Grouped report: `Docs/researches/groups/group-006003-f7bf96d33c59_research.md`

## `sources/llvm-project/clang/test/OpenMP/teams_distribute_parallel_for_simd_num_teams_messages.cpp`
Purpose: focused diagnostic test for the `num_teams` clause on `teams distribute parallel for simd`, covering syntax, type checking, positivity constraints, duplicates, and template instantiation.

Important symbols/configuration:
- `RUN:` lines use `-verify` under both `-fopenmp` and `-fopenmp-simd`.
- Template `tmain<T, int C>` checks both value-dependent legal use (`num_teams(C)`) and invalid type-name use (`num_teams(T)`).
- Tests malformed clause forms: missing parens, empty parens, unmatched parens, and extra trailing `)`.
- Semantic cases include non-integral ternary of `char *`, duplicate `num_teams`, incomplete `S1`, negative constants, unsigned negative literal spelling, and floating-point literal rejection.
- `main` duplicates coverage in non-template context and anchors instantiation with `tmain<int, 10>(argc)`.

Dependencies:
- Clang OpenMP clause parser/sema and template instantiation diagnostics.

Integration role:
- Narrow regression suite for one clause, likely ensuring consistent behavior across pragma parsing and value checking in both dependent and non-dependent contexts.

Risks:
- Because `-10u` is accepted here, anyone reading casually might misread the intended rule; the test reflects constant-expression typing behavior rather than a simple textual negativity rule.
- Duplicate template/non-template coverage increases maintenance but guards both diagnostic paths.

Study notes:
- This file is useful for understanding the exact semantic contract: `num_teams` expects an integral expression and rejects compile-time strictly negative signed constants.
- The split between `C` and `T` demonstrates the difference between a non-type template parameter and a type parameter in clause parsing.
