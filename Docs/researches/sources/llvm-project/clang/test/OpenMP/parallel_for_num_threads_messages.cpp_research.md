# Research: sources/llvm-project/clang/test/OpenMP/parallel_for_num_threads_messages.cpp

Source group: `group-005895-e4df70b3fa66`
Grouped report: `Docs/researches/groups/group-005895-e4df70b3fa66_research.md`

## `sources/llvm-project/clang/test/OpenMP/parallel_for_num_threads_messages.cpp`
Purpose: diagnostics for `num_threads(...)` on `parallel for`.

Important symbols/configuration: `tmain<T,S,N>` and `main` check malformed syntax, non-integral expressions (`char *`), duplicate clauses, bad identifiers (`S`, `S1`), side-effect expressions, and non-positive constant template arguments.

Dependencies/integration: depends on clause parser and scalar/integral semantic checks for thread-count expressions.

Risks/study notes: comparatively narrow file; main interest is that `num_threads` accepts runtime expressions but still requires integral/unscoped-enum type and positive constant values when the expression is manifestly constant.
