# Research: sources/llvm-project/llvm/include/llvm/Frontend/OpenMP/CMakeLists.txt

Source group: `group-006194-7cf431fff6dc`
Grouped report: `Docs/researches/groups/group-006194-7cf431fff6dc_research.md`

## `sources/llvm-project/llvm/include/llvm/Frontend/OpenMP/CMakeLists.txt`
- Purpose: TableGen build rules for OpenMP directive support.
- Build steps: analogous to OpenACC; uses `OMP.td`, generates `OMP.h.inc` and `OMP.inc`, and exports target `omp_gen`.
- Integration role: enables generated directive metadata for LLVM OpenMP frontend/common code.
