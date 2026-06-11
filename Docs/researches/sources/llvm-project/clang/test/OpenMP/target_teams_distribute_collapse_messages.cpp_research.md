# Research: sources/llvm-project/clang/test/OpenMP/target_teams_distribute_collapse_messages.cpp

Source group: `group-005944-e537cf4130a1`
Grouped report: `Docs/researches/groups/group-005944-e537cf4130a1_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_collapse_messages.cpp`
Purpose: parser/semantic diagnostics test for malformed or invalid `collapse` clauses on `target teams distribute`.

Important symbols/configuration:
- Uses both template `tmain<T,S,N,ST>` and non-template `main`.
- `// expected-error`, `expected-note`, and `expected-warning` encode exact diagnostics across C++98/C++11 and `-fopenmp` / `-fopenmp-simd`.
- Cases cover missing parentheses, empty clauses, non-constant expressions, non-positive values, duplicate `collapse`, type misuse, and too few nested loops.

Dependencies/integration role:
- Exercises pragma parser and semantic validation rather than IR generation.
- Template instantiations force diagnostics in dependent contexts (`tmain<int, char, 1, 0>` and `tmain<int, char, -1, -2>`).

Risks:
- Fragile to wording changes in diagnostics and to standard-mode-dependent constant-expression rules.
- Some expectations rely on multiple simultaneous errors from one malformed pragma.

Study notes:
- The key semantic rule under test is that `collapse(N)` requires exactly `N` immediately following loops.
- Several cases intentionally verify recovery behavior after syntax damage, not just primary rejection.
