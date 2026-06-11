# Research: sources/llvm-project/clang/test/SemaOpenMP/riscv-vector-with-openmp.c

Source group: `group-006091-703b86465d1d`
Grouped report: `Docs/researches/groups/group-006091-703b86465d1d_research.md`

## `sources/llvm-project/clang/test/SemaOpenMP/riscv-vector-with-openmp.c`
Purpose: smoke test that RISC-V vector builtin types are accepted in OpenMP regions. Important symbols: `__rvv_int32m1_t`, `#pragma omp parallel`. Dependencies: riscv target with `+v`, OpenMP enabled. Integration role: compatibility guard similar to the SVE test. Risks: only positive coverage. Study notes: again, the point is absence of spurious diagnostics.
