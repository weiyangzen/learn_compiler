# Research: sources/llvm-project/clang/test/OpenMP/master_taskloop_loop_messages.cpp

Source group: `group-005880-bfcd4f7292d4`
Grouped report: `Docs/researches/groups/group-005880-bfcd4f7292d4_research.md`

## `sources/llvm-project/clang/test/OpenMP/master_taskloop_loop_messages.cpp`
- Purpose: canonical-loop validator for `master taskloop`, covering integer loops, pointer/random-access iterator loops, template-instantiated loop steps, and prohibited control flow.
- Important symbols/configuration: `test_iteration_spaces`, `test_with_random_access_iterator`, `TC`, `dotest_gt`, `test_loop_break`, and `test_loop_eh` drive diagnostics for initializer/condition/increment canonical form, loop-step sign consistency, `collapse`, iterator arithmetic requirements, `threadprivate` loop vars, and `break`/`return`/exception behavior inside taskloop regions.
- Dependencies/integration role: exercises Sema checks shared with OpenMP `for`-like constructs but specialized to `master taskloop`; version labels `omp4` vs `omp5` show changed acceptance of `!=`. Study notes/risk: iterator cases are especially ABI-adjacent because they depend on overload resolution for `operator-`, `operator+`, `+=`, and category traits.
