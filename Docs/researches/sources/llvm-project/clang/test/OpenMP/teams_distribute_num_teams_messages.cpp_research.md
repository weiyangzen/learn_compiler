# Research: sources/llvm-project/clang/test/OpenMP/teams_distribute_num_teams_messages.cpp

Source group: `group-005990-7d18a0504cd5`
Grouped report: `Docs/researches/groups/group-005990-7d18a0504cd5_research.md`

## `sources/llvm-project/clang/test/OpenMP/teams_distribute_num_teams_messages.cpp`
- Purpose: parser and semantic diagnostics test for the `num_teams(...)` clause on `teams distribute`.
- Important symbols/configuration: `tmain<T,C>()` checks both non-type template arguments and dependent expressions; `main()` repeats the cases concretely. Cases cover missing parentheses, empty clause, extra trailing tokens, non-value identifiers (`T`, `S1`), non-integral expressions, duplicate clauses, and negative constants.
- Dependencies: uses `-verify` under both `-fopenmp` and `-fopenmp-simd`. Depends on OpenMP clause parsing plus constant-expression validation for strictly positive team counts.
- Integration role: ensures Clang rejects malformed `num_teams` syntax and bad operand types early, while still allowing ordinary integral expressions and unsigned wraparound cases like `-10u`.
- Risks: the test intentionally locks down exact diagnostics for both parse and semantic phases, so changes in positivity analysis or parser recovery can break expected outputs. The `-10u` acceptance is easy to misread and would be a likely regression target.
- Study notes: this file is much narrower than the others; its value is in distinguishing syntax errors from expression-type errors from semantic positivity checks. The template form also confirms that `C` is accepted as a value while type parameter `T` is not.
