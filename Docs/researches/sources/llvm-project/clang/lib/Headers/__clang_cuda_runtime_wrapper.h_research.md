# Research: sources/llvm-project/clang/lib/Headers/__clang_cuda_runtime_wrapper.h

Source group: `group-004921-3d395e0388f0`
Grouped report: `Docs/researches/groups/group-004921-3d395e0388f0_research.md`

## `sources/llvm-project/clang/lib/Headers/__clang_cuda_runtime_wrapper.h`
- Purpose: the central Clang CUDA compatibility shim, intended to be compiler `-include`d, that coerces NVIDIA’s headers into a form usable by Clang for both host and device compilation phases.
- High-level flow: includes forward math declarations early; temporarily defines `__CUDACC__`; preloads standard headers; probes `CUDA_VERSION`; rewrites macro state (`__CUDA_ARCH__`, `__CUDABE__`, `__CUDA_LIBDEVICE__`, `__host__`, `__forceinline__`) to expose the right branches of CUDA headers.
- Important compatibility hacks: sets fake `__CUDA_ARCH__=9999` during host-side inclusion, suppresses some CUDA include guards, remaps `nv_weak`, emulates `__nvvm_memcpy`/`__nvvm_memset`, undefines problematic `__cxa_*` macros, adds macOS `__signbitd`, and works around libstdc++/libc++ math header guards.
- Clang-owned injections: includes `__clang_cuda_libdevice_declares.h`, `__clang_cuda_device_functions.h`, `__clang_cuda_math.h`, `__clang_cuda_texture_intrinsics.h`, `__clang_cuda_intrinsics.h`, `__clang_cuda_cmath.h`, and `__clang_cuda_complex_builtins.h`; also redefines pure versions of `__isGlobal/__isShared/__isConstant/__isLocal`.
- Runtime ABI additions: declares device `vprintf`, `malloc`, `free`, `printf`, `__assertfail`, provides `std::malloc/free`, builtin-variable conversions to `dim3`/`uint3`, and (CUDA 9.2+) `__cudaPushCallConfiguration`.
- Integration role: this is the umbrella header that stitches CUDA’s shipped headers together with Clang’s replacement overlays, effectively defining the CUDA frontend environment seen by user code.
- Risks/study notes: extremely version-fragile by design; comments admit reliance on specific CUDA header internals. Macro push/pop discipline is critical, and small CUDA header changes can invalidate assumptions. Texture support is explicitly gated on C++11 for CUDA 9+.
