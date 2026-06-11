# Research: sources/llvm-project/clang/test/OpenMP/parallel_for_loop_messages.cpp

Source group: `group-005895-e4df70b3fa66`
Grouped report: `Docs/researches/groups/group-005895-e4df70b3fa66_research.md`

## `sources/llvm-project/clang/test/OpenMP/parallel_for_loop_messages.cpp`
Purpose: exhaustive canonical-loop-form diagnostic test for `parallel for`, including integer loops, pointer/random-access-iterator loops, control-flow restrictions, template-dependent step analysis, and version differences between OpenMP 4 and 5.

Important symbols/configuration: `test_iteration_spaces`, `test_with_random_access_iterator`, `TC<IT,ST>`, `dotest_gt`, `test_loop_break`, and `test_loop_eh` each target a specific rule family. Custom iterator classes (`GoodIter`, `Iter0`, `Iter1`) force overload-resolution and iteration-count calculation paths.

Dependencies/integration: heavily exercises SemaOpenMP canonical loop recognition, iterator arithmetic checks, step-sign analysis, data-sharing rules for loop vars, and structured-block enforcement (`break`, `return`, exceptions).

Risks/study notes: one of the highest-value semantic tests here. The iterator sections show that OpenMP loop legality is tied to calculable iteration space, not just syntactic `for` shape.
