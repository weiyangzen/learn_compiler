# Research: sources/llvm-project/libc/cmake/caches/gpu.cmake

## Purpose
This cache preset configures a multi-runtime LLVM build for GPU libc targets.

## Important APIs/Data Structures
It sets `LLVM_ENABLE_PROJECTS` to include `clang`, `clang-tools-extra`, and `lld`; sets `LLVM_RUNTIME_TARGETS` to `default`, `amdgcn-amd-amdhsa`, and `nvptx64-nvidia-cuda`; and enables `compiler-rt;libc` for the AMDGPU and NVPTX runtimes.

## Control Flow
CMake reads the cache, configures host/default plus GPU runtime targets, and builds compiler-rt and libc for each GPU runtime triple.

## Dependencies
It depends on LLVM runtimes multi-target support and toolchain support for AMDGPU and NVPTX.

## Integration Points
The preset is used to build GPU libc and its supporting compiler runtime alongside Clang and LLD.

## Risks
The runtime target list is broad and may require both ROCm/AMDGPU and CUDA/NVPTX toolchain pieces depending on later build options. The line contains a trailing space in the cache string, which should be harmless but is worth preserving carefully.

## Test/Build Signals
CMake should configure runtime builds for `amdgcn-amd-amdhsa` and `nvptx64-nvidia-cuda` with libc enabled.
