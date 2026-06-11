# Research: sources/llvm-project/clang/test/OpenMP/target_teams_distribute_simd_thread_limit_messages.cpp

Source group: `group-005969-99da4dd253fb`
Grouped report: `Docs/researches/groups/group-005969-99da4dd253fb_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_simd_thread_limit_messages.cpp`
- Purpose: diagnostic coverage for `thread_limit(...)` on `target teams distribute simd`.
- Important symbols/configuration: template `tmain<T,C>()` and `main()` test valid integral expressions, type/value misuse (`T`, `S1`), syntax errors, duplicate clauses, negative values, unsigned wraparound acceptance (`-10u`), and non-integral expressions (`3.14`, ternary over `char *`).
- Dependencies: `-verify` with C++11, plus template instantiation note at the end.
- Integration role: ensures parser/Sema enforce that `thread_limit` takes one integral or unscoped-enum expression, appears once, and is strictly positive when the value is known.
- Risks: acceptance of `-10u` is intentional but subtle; a future “more intuitive” diagnostic change could break this test. Template/non-template duplication broadens coverage but repeats maintenance surface.
- Study notes: useful distinction here is between type-category rejection (“must have integral or unscoped enumeration type”) and value-range rejection (“strictly positive integer value”). The test also shows `thread_limit` is not restricted to ICEs; ordinary integral expressions are accepted.
