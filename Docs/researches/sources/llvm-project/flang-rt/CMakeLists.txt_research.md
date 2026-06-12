# Research: sources/llvm-project/flang-rt/CMakeLists.txt

## Purpose

`flang-rt/CMakeLists.txt` is the top-level runtimes-build entry for the Flang runtime library. It validates the build mode, configures compiler and platform options, selects libc/libc++ providers, enables optional CUDA support and tests, adds runtime subdirectories, and installs public runtime headers.

## Important APIs/Data Structures

- Cache options include `FLANG_RT_LIBC_PROVIDER`, `FLANG_RT_LIBCXX_PROVIDER`, `FLANG_RT_ENABLE_STATIC`, `FLANG_RT_ENABLE_SHARED`, `FLANG_RT_INCLUDE_TESTS`, `FLANG_RT_EXPERIMENTAL_OFFLOAD_SUPPORT`, and `FLANG_RT_INCLUDE_CUF`.
- It defines `FLANG_RT_SOURCE_DIR`, `FLANG_RT_BINARY_DIR`, `FLANG_SOURCE_DIR`, and the `flang-rt` aggregate target.
- CMake checks populate symbols and flags such as `HAVE_STRERROR_R`, `HAVE_DECL_STRERROR_S`, `FLANG_RT_HAS_FNO_LTO_FLAG`, and `LINKER_AS_NEEDED_OPT`.

## Control Flow

The file rejects non-runtimes builds, patches older CMake versions to recognize Flang, enables Fortran, loads Flang runtime modules, defines options, validates providers/offload settings, probes system capabilities, includes `HandleLibs`, sets C++17, configures generated headers, adds `lib`, optional `examples`, and tests or a placeholder `check-flang-rt`, then installs headers when toolchain-only installs are not requested.

## Dependencies

It depends on LLVM's runtimes build system, Flang CMake modules, compiler-rt handling, optional CUDA toolkit, Threads, Backtrace, libc common utilities, and generated LLVM configuration variables.

## Integration Points

This file is the root that `LLVM_ENABLE_RUNTIMES=flang-rt` enters. It feeds variables consumed by `AddFlangRT.cmake`, `AddFlangRTOffload.cmake`, `HandleLibs.cmake`, runtime library CMake files, tests, examples, and installation targets.

## Risks

Misconfigured provider names are fatal. Shared builds are disabled on Windows and CUDA offload has additional restrictions. Test generation is disabled for GPU default triples and when no library variant is enabled. Flag probes can behave differently under cross compilation.

## Test/Build Signals

Good signals include successful runtimes configuration, creation of `flang-rt`, generated `config.h`, built static/shared runtime targets according to options, optional `check-flang-rt`, and installed headers under `include/flang-rt/runtime`.
