# Research: sources/llvm-project/clang/test/OpenMP/generic_loop_codegen.cpp

Source group: `group-005873-fee7c089cb14`
Grouped report: `Docs/researches/groups/group-005873-fee7c089cb14_research.md`

## `sources/llvm-project/clang/test/OpenMP/generic_loop_codegen.cpp`
Purpose: IR regression for `#pragma omp loop collapse(2) reduction(+:z) lastprivate(j) bind(thread)`.

Important symbols/configuration: single function `foo(int t)` is lowered into a collapsed linear iteration space with captured bounds, computed flattened trip count, reconstructed `i/j` from the flattened IV, private reduction accumulator `Z13`, and final write-back to `j` and `z`. Both normal compile and PCH replay are checked, including vectorization access-group metadata.

Dependencies/integration role: verifies frontend codegen for generic loop canonicalization, collapse math, reduction privatization, and lastprivate restoration without involving full parallel runtime outlining.

Risks/study notes: implementation-heavy; even internal IV reconstruction refactors can break it. Useful for studying how Clang flattens nested loops for generic loop codegen.
