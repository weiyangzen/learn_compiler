# Research: sources/llvm-project/flang-rt/cmake/modules/AddFlangRTOffload.cmake

## Purpose

`AddFlangRTOffload.cmake` defines `enable_cuda_compilation`, a helper that converts a Flang runtime library's sources into CUDA-capable builds and additionally creates a PTX archive variant for CUDA offload runtime support.

## Important APIs/Data Structures

- The macro is active only when `FLANG_RT_EXPERIMENTAL_OFFLOAD_SUPPORT` is `CUDA`.
- It configures `${name}.static`, `obj.${name}PTX`, and `${name}PTX`.
- Source properties set `LANGUAGE CUDA`, CUDA compile options, `CUDA_PTX_COMPILATION`, and `CUDA_SEPARABLE_COMPILATION`.

## Control Flow

When CUDA offload is enabled, the macro rejects shared runtime builds, enables CUDA language, marks supported files as CUDA, selects Clang or NVIDIA CUDA options, builds a PTX object library and static archive via `add_flangrt_library`, optionally suppresses global variable definitions for PTX, and adds libcu++ include paths and `RT_USE_LIBCUDACXX` when configured.

## Dependencies

It depends on `add_flangrt_library`, CUDA language support, CMake CUDA compiler identification, `FLANG_RT_LIBCUDACXX_PATH`, and top-level offload configuration variables.

## Integration Points

Runtime library CMake files can call this macro after creating the base runtime target. It coordinates with the top-level `FLANG_RT_EXPERIMENTAL_OFFLOAD_SUPPORT` option and CUDA-specific compile definitions consumed by runtime source.

## Risks

Shared libraries are fatal under CUDA offload. Treating sources as CUDA can expose host/device annotation or library availability issues. PTX archives are not normal object archives, so downstream consumers must understand their contents.

## Test/Build Signals

A CUDA-enabled configuration should produce the static runtime target plus `${name}PTX` and `obj.${name}PTX` with PTX compilation properties. Non-CUDA configurations should leave sources untouched.
