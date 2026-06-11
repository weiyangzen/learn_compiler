# Research: sources/llvm-project/clang/test/OpenMP/parallel_master_taskloop_simd_num_tasks_messages.cpp

Source group: `group-005904-69dfa5f98e2d`
Grouped report: `Docs/researches/groups/group-005904-69dfa5f98e2d_research.md`

## `sources/llvm-project/clang/test/OpenMP/parallel_master_taskloop_simd_num_tasks_messages.cpp`
- Purpose: focused diagnostic test for the `num_tasks` clause on `parallel master taskloop simd`.
- Important symbols are `foo`, `foobool`, forward-declared `S1`, templated `tmain`, and `main`; both template and non-template contexts are exercised.
- The test checks missing/empty parentheses, malformed expressions, duplicate `num_tasks`, non-value names, stray trailing tokens, positivity requirements (`> 0`), and mutual exclusivity with `grainsize`.
- Integration role: this isolates one clause’s parser and semantic contract so regressions are easy to attribute, unlike the broader “misc” files.
- Dependencies are limited to Clang `-verify`, OpenMP clause semantics, and template instantiation notes. No runtime behavior is involved.
- Risk is low but the diagnostic surface is narrow and wording-sensitive. Study note: the most relevant rule encoded here is that `num_tasks` must be a strictly positive integer expression and cannot coexist with `grainsize`.
