# Research: sources/llvm-project/clang/test/OpenMP/split_codegen.cpp

Source group: `group-005916-364459b1abe1`
Grouped report: `Docs/researches/groups/group-005916-364459b1abe1_research.md`

## `sources/llvm-project/clang/test/OpenMP/split_codegen.cpp`
Primary host IR regression suite for `#pragma omp split counts(...)`, including constant/variable trip counts, `omp_fill` in all positions, negative starts, zero-size first partitions, multiple fixed partitions, non-unit steps, decrementing loops, range-for, and constructor context. The generated IR checks revolve around synthetic `.split.iv` induction variables, precomputed captured bounds, partition boundaries, and preservation of loop metadata through PCH round-trip. Dependencies are OpenMP 6.0 parsing, canonical loop analysis, transformation/codegen, C++ range-for lowering, and PCH serialization. Risks are off-by-one partition math, signed/unsigned mishandling, and failure to preserve transformed structure through PCH; study the different arithmetic formulas per loop shape.
