# Research: sources/llvm-project/clang/lib/Headers/openmp_wrappers/__clang_openmp_device_functions.h

Source group: `group-004939-8b3a48c01af8`
Grouped report: `Docs/researches/groups/group-004939-8b3a48c01af8_research.md`

## `sources/llvm-project/clang/lib/Headers/openmp_wrappers/__clang_openmp_device_functions.h`
Purpose: OpenMP offload shim that injects device-library declarations/definitions for NVPTX, AMDGCN, and SPIR-V, then supplies fallback C++ `new`/`delete` operators for device code. Key mechanisms are `#pragma omp begin/end declare variant`, temporary macro spoofing (`__CUDA__`, `__device__`, `__OPENMP_*`), and the inline global allocation operators backed by `malloc`/`free`. Dependencies are the target-specific `__clang_*_libdevice_declares.h`/`__clang_cuda_device_functions.h` headers and `<cstdlib>`; integration-wise this is a compiler-supplied compatibility layer so OpenMP target regions can call libdevice entry points and use basic C++ allocation without `<new>`. Risks/study notes: behavior is target-macro gated, sized delete ignores `size`, and any ABI assumptions come from the included device headers rather than this file.
