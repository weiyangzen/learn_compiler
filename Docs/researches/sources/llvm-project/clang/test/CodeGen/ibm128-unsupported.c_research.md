# Research: sources/llvm-project/clang/test/CodeGen/ibm128-unsupported.c

Source group: `group-005767-51fcee18b3f6`
Grouped report: `Docs/researches/groups/group-005767-51fcee18b3f6_research.md`

## `sources/llvm-project/clang/test/CodeGen/ibm128-unsupported.c`
Purpose: expected-error test for OpenMP offload when the device target lacks `__ibm128` support. Symbols are `foo` and `loop`; the host compiles to bitcode first, then the device compile diagnoses the unsupported call inside `#pragma omp target parallel`. Dependencies are host/device OpenMP compilation, aux triple handling, and type-support validation. Integration role is cross-target semantic diagnostics.
