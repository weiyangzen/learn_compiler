# Research: sources/llvm-project/clang/test/Headers/amdgcn-openmp-device-math-complex.c

Source group: `group-005824-9066a5b0410c`
Grouped report: `Docs/researches/groups/group-005824-9066a5b0410c_research.md`

## `sources/llvm-project/clang/test/Headers/amdgcn-openmp-device-math-complex.c`
Purpose: checks device-side OpenMP compilation on AMDGCN gets complex arithmetic helpers (`__divdc3`, `__muldc3`, `__divsc3`, `__mulsc3`) with the expected LLVM builtin usage. Integration is host IR plus device compilation with OpenMP wrappers and local math fixtures, making it a good study point for complex-number runtime support on GPU targets.
