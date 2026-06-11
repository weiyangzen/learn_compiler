# Research: sources/llvm-project/clang/test/OpenMP/taskloop_num_tasks_messages.cpp

Source group: `group-005982-38e3558d9f95`
Grouped report: `Docs/researches/groups/group-005982-38e3558d9f95_research.md`

## `sources/llvm-project/clang/test/OpenMP/taskloop_num_tasks_messages.cpp`
- Purpose/config: negative tests for `num_tasks(...)` on `taskloop`, built in normal and simd-only modes with high error limit.
- Important symbols/dependencies: `tmain` and `main` duplicate the same cases across template and non-template contexts; checks malformed parentheses, duplicate clauses, non-value names (`S`, `S1`), non-positive values, and `grainsize`/`num_tasks` mutual exclusion.
- Integration/risk/study notes: protects clause-expression parsing and semantic validation of strictly positive integer arguments; template instantiations ensure diagnostics remain stable with dependent expressions.
