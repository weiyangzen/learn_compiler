# Research: sources/llvm-project/clang/test/OpenMP/split_trip_volatile.c

Source group: `group-005917-82085aeab671`
Grouped report: `Docs/researches/groups/group-005917-82085aeab671_research.md`

## `sources/llvm-project/clang/test/OpenMP/split_trip_volatile.c`
Purpose: codegen test ensuring `omp split` respects volatile loop bounds. Important symbols/config: global `volatile int n`, function `f`, `-O0 -emit-llvm`, checks for `load volatile i32, ptr @n` and `.split.iv`. Dependencies: Clang OpenMP lowering and LLVM IR verifier. Integration role: validates trip-count capture does not strip volatility during split-loop canonicalization. Risks/study notes: protects against speculative/non-volatile bound loads when generating split segments.
