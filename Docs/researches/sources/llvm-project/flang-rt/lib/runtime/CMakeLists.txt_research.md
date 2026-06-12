# Research: sources/llvm-project/flang-rt/lib/runtime/CMakeLists.txt

## Purpose

`lib/runtime/CMakeLists.txt` builds the main Flang runtime library variants and selects source sets for host, GPU, CUDA offload, Windows, tests, and optional REAL(16) math support.

## Important APIs/Data Structures

Key CMake constructs include `supported_sources`, `host_sources`, `gpu_sources`, header globs, `FortranFloat128MathILib` property import, source-set selection, `add_flangrt_library(flang_rt.runtime ...)`, `enable_cuda_compilation()`, and Windows helper `add_win_flangrt_runtime()`.

## Control Flow

CMake probes backtrace support, defines common/host/gpu source lists, imports any interface REAL(16) math sources and compile definitions, selects the final source list by target triple/offload mode, and then builds static/shared or Windows static variants with module-directory separation.

## Dependencies

It depends on `AddFlangRTOffload`, `find_package(Backtrace)`, runtime source files, public/private header globs, optional quadmath interface properties, LLVM target triple, CUDA offload settings, and `add_flangrt_library`.

## Integration Points

This is the central build script for `flang_rt.runtime`; CUDA and quadmath CMake files feed into it through source selection, compile definitions, and link dependencies.

## Risks

Source-set divergence across host/GPU/CUDA can hide missing device-safe code. Interface source properties must propagate definitions and include paths. Windows variants must keep MSVC runtime and Fortran module directories distinct.

## Test/Build Signals

Build signals are successful CMake configuration for non-Windows, Windows, GPU target triples, CUDA experimental offload, unit-test alias creation, and optional f128 source import.
