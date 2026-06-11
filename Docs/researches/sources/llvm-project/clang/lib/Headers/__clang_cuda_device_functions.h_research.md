# Research: sources/llvm-project/clang/lib/Headers/__clang_cuda_device_functions.h

Source group: `group-004921-3d395e0388f0`
Grouped report: `Docs/researches/groups/group-004921-3d395e0388f0_research.md`

## `sources/llvm-project/clang/lib/Headers/__clang_cuda_device_functions.h`
- Purpose: defines Clang-owned CUDA device wrappers for many legacy CUDA builtins that NVIDIA headers stopped providing directly in usable form, including votes, bit ops, atomics, conversions, fast math entrypoints, fences, clocks, and packed-video intrinsics.
- Key configuration: `__DEVICE__` expands to `static __device__ __forceinline__` for CUDA, or a host-compiler-friendly always-inline form for `__OPENMP_NVPTX__`; file is hard-gated to CUDA 9+ except OpenMP mode.
- Important symbols: thin wrappers like `__all`, `__ballot`, `__fAtomicAdd`, `__iAtomicCAS`, `__threadfence*`, `clock64`, plus `memcpy`/`memset` device shims. The `__prof_trigger` macro emits `pmevent`.
- Version split: for `CUDA_VERSION >= 9000 && < 9020`, packed vector ops (`__vabs2`, `__vadd4`, etc.) call `__nv_*` symbols; for `>= 9020`, Clang reimplements them with inline PTX plus helpers like `__bool2mask`, and includes a documented `ptxas` workaround in `__vmaxs2`.
- Dependencies: relies on prior declarations of `__nv_*` libdevice functions and `__nvvm_*` intrinsics, plus CUDA/OpenMP predefined macros. Several unsigned atomics are implemented by casting to signed intrinsic entrypoints.
- Integration role: this is the main device-side ABI compatibility layer used by `__clang_cuda_runtime_wrapper.h` to make Clang-generated CUDA source behave like NVCC-visible runtime/device headers.
- Risks/study notes: semantics depend heavily on CUDA version and architecture support; inline-PTX fallbacks are correctness-sensitive; pointer casts in atomic wrappers assume identical integer widths/layout; OpenMP mode intentionally omits some declarations like `clock()` and `memcpy`/`memset`.
