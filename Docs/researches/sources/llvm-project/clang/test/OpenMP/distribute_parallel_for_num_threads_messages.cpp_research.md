# Research: sources/llvm-project/clang/test/OpenMP/distribute_parallel_for_num_threads_messages.cpp

Source group: `group-005856-2c25655ab18f`
Grouped report: `Docs/researches/groups/group-005856-2c25655ab18f_research.md`

## `sources/llvm-project/clang/test/OpenMP/distribute_parallel_for_num_threads_messages.cpp`
- Purpose: negative parser/semantic test for `#pragma omp distribute parallel for num_threads(...)` inside `target` + `teams`, exercised under both `-fopenmp` and `-fopenmp-simd` with `-verify`.
- Important symbols: `foo()` is the loop body sink; `foobool(int)` supplies a non-integer-but-convertible expression; forward-declared `S1` and template parameter `S` are used to trigger “not a value” diagnostics; template `tmain<T,S,N>` checks instantiation-time behavior and constant-expression validation for `N`.
- Coverage: malformed syntax (`num_threads` without `(`, empty clause, unmatched parens), duplicate `num_threads` clauses, extra-token warning, non-integral expressions (`char *`), invalid identifiers/types, assignment expressions, and non-positive arguments (`-5`, template `N == -1`).
- Dependencies/configuration: relies on Clang `-verify` comment diagnostics and OpenMP parsing in combined `target/teams/distribute parallel for`; `-Wuninitialized` also matters because `z` is intentionally used in expressions like `argc + z`.
- Integration role: guards the front-end diagnostic contract for `num_threads` on this combined directive, including template instantiation notes from `main()` into `tmain<int,char,3>` and `tmain<int,char,-1>`.
- Risks: diagnostics are intentionally wording-sensitive; parser recovery behavior like “extra tokens ... are ignored” can break if clause parsing changes. The test also couples semantic checks to current treatment of `bool`, pointers, and positivity rules.
- Study notes: this file is useful for understanding how Clang separates syntax errors, type-category checks, and constant-value checks for OpenMP clauses, especially when errors surface only after template substitution.
