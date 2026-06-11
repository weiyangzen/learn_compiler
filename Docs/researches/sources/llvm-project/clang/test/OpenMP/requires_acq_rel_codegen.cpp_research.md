# Research: sources/llvm-project/clang/test/OpenMP/requires_acq_rel_codegen.cpp

Source group: `group-005909-fd2c2f8280d0`
Grouped report: `Docs/researches/groups/group-005909-fd2c2f8280d0_research.md`

## `sources/llvm-project/clang/test/OpenMP/requires_acq_rel_codegen.cpp`
- Purpose: codegen test for `#pragma omp requires atomic_default_mem_order(acq_rel)`.
- Important configuration: checks both direct compile and PCH round-trip; also verifies `-fopenmp-simd` emits no OpenMP runtime calls.
- Important symbols: header guard `HEADER`, top-level `#pragma omp requires`, and `foo()` containing `atomic read`, `write`, plain `atomic`, `atomic update`, and `atomic capture`.
- Dependencies: relies on OpenMP atomic lowering to LLVM IR and correct mapping from OpenMP default memory order to LLVM atomic orderings.
- Integration role: asserts that read becomes `acquire`, write/update become `release`, and capture becomes `acq_rel`.
- Risks covered: incorrect default memory order propagation, inconsistent ordering across atomic forms, or serialization/PCH dropping the TU-level `requires` state.
- Study notes: the `SIMD-ONLY0-NOT` check is important: parsing the directive in OpenMP SIMD mode must not drag in runtime/offload support.
