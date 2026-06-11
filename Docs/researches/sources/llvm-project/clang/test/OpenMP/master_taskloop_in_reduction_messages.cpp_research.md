# Research: sources/llvm-project/clang/test/OpenMP/master_taskloop_in_reduction_messages.cpp

Source group: `group-005879-664a94caebdb`
Grouped report: `Docs/researches/groups/group-005879-664a94caebdb_research.md`

## `sources/llvm-project/clang/test/OpenMP/master_taskloop_in_reduction_messages.cpp`
Purpose: semantic diagnostics for `in_reduction(...)` on `master taskloop`, including syntax, operator legality across OpenMP 5.1/5.2/6.0, matching against enclosing `task_reduction`, object identity across threads, and type restrictions. It also covers allocator warnings and threadprivate/shared/const restrictions.
Important symbols/configuration: `foobar*` helpers test matching/mismatching reduction operators and custom `declare reduction(red:int:...)`; classes `S1`-`S6`; threadprivate `h` and `B::x`; templated `tmain<T>`; and version-tagged `omp51/52/60` diagnostics. Negative cases intentionally omit enclosing `taskgroup` reductions or mismatch reduction operations.
Dependencies/integration: exercises parser, reduction-identifier resolution, taskgroup/taskloop linkage rules, C++ operator overload lookup, and version-specific policy for `-` reductions. It also validates that `in_reduction` items reference the same object in all threads.
Risks/study notes: semantically dense and version-sensitive, especially around deprecated/removed minus reductions and matching against enclosing `task_reduction`. This is the main Sema reference for `in_reduction` on master-taskloop.
