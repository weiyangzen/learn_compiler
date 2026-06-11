# Research: sources/llvm-project/clang/test/OpenMP/cancellation_point_messages.cpp

Source group: `group-005846-0c612ad62ca0`
Grouped report: `Docs/researches/groups/group-005846-0c612ad62ca0_research.md`

## `sources/llvm-project/clang/test/OpenMP/cancellation_point_messages.cpp`
Purpose: negative diagnostic suite for `#pragma omp cancellation point` syntax, allowed target kinds, region legality, and immediate-substatement restrictions. Important coverage parallels `cancel_messages.cpp`, but for the two-token directive form. Dependencies are parser recovery, OpenMP context checking, and clause filtering. Integration role: ensures `cancellation point` accepts only `for`, `parallel`, `sections`, or `taskgroup`, rejects extra clauses like `untied`/`allocate`, and enforces enclosing-region rules. Study note: together with `cancel_messages.cpp`, this file documents the semantic difference between a cancellation request and a cancellation poll, while sharing most structural restrictions.
