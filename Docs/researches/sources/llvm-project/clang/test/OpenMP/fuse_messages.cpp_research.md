# Research: sources/llvm-project/clang/test/OpenMP/fuse_messages.cpp

Source group: `group-005873-fee7c089cb14`
Grouped report: `Docs/researches/groups/group-005873-fee7c089cb14_research.md`

## `sources/llvm-project/clang/test/OpenMP/fuse_messages.cpp`
Purpose: semantic diagnostics for OpenMP 6.0 `fuse`.

Important symbols/configuration: invalid cases include non-loop statements after `fuse`, mixed loop/non-loop block contents, forbidden `omp for` as a loop-generating construct here, missing statements, unexpected clauses like `final`, noncanonical loop increments, empty loop sequences, `omp unroll full` interaction, and `looprange` bounds/extent checking. Template functions cover non-dependent, value-dependent, and type-dependent `looprange` diagnostics with instantiation notes.

Dependencies/integration role: exercises parser and semantic validation for loop-sequence formation and `looprange` clause checking.

Risks/study notes: the file reveals that nested transformations contribute to loop counting, and that `looprange` overflow diagnostics are computed against the transformed sequence, not just syntactic top-level loops.
