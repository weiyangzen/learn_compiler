# Research: sources/llvm-project/clang/test/OpenMP/target_data_no_device_codegen.cpp

Source group: `group-005919-19638bf3c3c5`
Grouped report: `Docs/researches/groups/group-005919-19638bf3c3c5_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_data_no_device_codegen.cpp`
- Purpose: ensures `use_device_ptr` degenerates cleanly when compiling without offload targets.
- Important symbols/config:
  - Template `A<T>::foo()` contains `#pragma omp target data use_device_ptr(ptr)`.
  - Non-SIMD and SIMD checks both show no OpenMP runtime calls; the body just loads the stored pointer and copies it to `capture`.
- Dependencies: fallback/no-device OpenMP lowering, template instantiation.
- Integration role: proves host-only compilation preserves ordinary pointer semantics without emitting offload runtime scaffolding.
- Risks: narrow behavior check; mostly useful as a “no target target-data” regression.
- Study notes: compare with `CK3` in `target_data_codegen.cpp`; both validate absence of offload runtime calls when no device support is active.
