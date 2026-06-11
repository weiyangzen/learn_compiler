# Research: sources/llvm-project/clang/test/Headers/gpuintrin_lang.c

Source group: `group-005825-171d2fe05841`
Grouped report: `Docs/researches/groups/group-005825-171d2fe05841_research.md`

## `sources/llvm-project/clang/test/Headers/gpuintrin_lang.c`
- Purpose: Language-mode coverage for `<gpuintrin.h>` across CUDA, HIP, OpenCL, OpenMP, SYCL, and even C89.
- Notes: `foo()` only calls `__gpu_thread_id_x`, but the emitted linkage/calling convention differs by mode (`dso_local`, `hidden`, `spir_func`, `sycl_external`); useful for understanding how the same header adapts to frontend dialect.
