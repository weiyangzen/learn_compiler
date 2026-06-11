# Research: sources/llvm-project/clang/test/OpenMP/teams_ast_print.cpp

Source group: `group-005984-0967e645b06a`
Grouped report: `Docs/researches/groups/group-005984-0967e645b06a_research.md`

## `sources/llvm-project/clang/test/OpenMP/teams_ast_print.cpp`
- Purpose: AST printer/PCH test for `teams`, `target teams`, `threadprivate`, and clause-rich `teams` directives in templated and instantiated contexts.
- Important symbols/config: template `S<T>` declares static `TS` and `#pragma omp threadprivate(TS)`; `tmain<T,C>` covers plain `teams`, `target`+`teams`, `default(none)`, `private`, `firstprivate`, `shared`, `reduction`, `num_teams(C)`, and `thread_limit(d*C)`; `main` adds local `threadprivate(a)` and more reduction forms.
- Integration/risk/study notes: this file is primarily about print fidelity of qualified names and clause formatting, including specialization substitution (`C` to `5`/`1`); study it when touching AST-print logic for combined target/teams directives or threadprivate name rendering.
