# Research: sources/llvm-project/clang/test/OpenMP/teams_distribute_simd_num_teams_messages.cpp

Source group: `group-006011-ce5ce9371c37`
Grouped report: `Docs/researches/groups/group-006011-ce5ce9371c37_research.md`

## `sources/llvm-project/clang/test/OpenMP/teams_distribute_simd_num_teams_messages.cpp`
Purpose: parser and semantic diagnostics for the `num_teams(...)` clause on `teams distribute simd`.

Important symbols/configuration: `tmain<T, C>` covers template-dependent cases, showing that non-type template parameter `C` is accepted while type parameter `T` is rejected as not being a value. Both template and non-template paths test missing parentheses, empty expressions, malformed trailing tokens, non-integral expressions (`char *`, `double`), duplicate `num_teams` clauses, incomplete-type references via `S1`, and positivity checks (`-2` rejected). `main` replays the same matrix in a concrete instantiation and records the template-instantiation note for `tmain<int, 10>`.

Dependencies/integration role: `clang_cc1 -verify` with both `-fopenmp` and `-fopenmp-simd`, plus `-ferror-limit 100`, ensures diagnostic coverage is not truncated. This test isolates clause-expression validation from other directive semantics.

Risks: expected behavior for `num_teams(-10u)` is intentionally non-error here, so future tightening around unsigned-negative spellings would require coordinated updates. Diagnostic spelling and duplicate-clause wording are also sensitive.

Study notes: this file is a good reference for the exact acceptance rule: `num_teams` wants an integral or unscoped enum expression and, when constant-evaluable, a strictly positive value.
