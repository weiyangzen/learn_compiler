# Research: sources/llvm-project/flang-rt/lib/cuda/CMakeLists.txt

## Purpose

`lib/cuda/CMakeLists.txt` defines the CUDA Fortran runtime support library variants.

## Important APIs/Data Structures

It calls `add_flangrt_library(flang_rt.cuda STATIC SHARED ...)`, sets a CUDA-versioned `OUTPUT_NAME`, adds private CUDA toolkit includes, installs with the toolchain, and links static/shared variants to matching runtime and CUDA runtime libraries.

## Control Flow

CMake compiles the listed CUDA wrapper sources into static and shared targets. If those variant targets exist, it links static against `flang_rt.runtime.static` plus `CUDA::cudart_static`, and shared against `flang_rt.runtime.shared` plus `CUDA::cudart`.

## Dependencies

It depends on `CUDAToolkit_VERSION_MAJOR/MINOR`, `CUDAToolkit_INCLUDE_DIRS`, CUDA imported targets, and the core runtime targets.

## Integration Points

This library supplies CUF allocation, descriptor, kernel launch, memory transfer, registration, and stream entry points used by lowered CUDA Fortran code.

## Risks

The library name embeds the CUDA major/minor version to avoid incompatible mixing; wrong toolkit variables or missing imported targets break configuration. Static/shared dependency mismatches can cause link or runtime CUDA ABI issues.

## Test/Build Signals

Build signals are generated `flang_rt.cuda.static` and/or `.shared` targets with expected versioned output names and successful linkage to CUDA runtime libraries.
