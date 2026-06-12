# Research: sources/llvm-project/libcxx/test/benchmarks/CMakeLists.txt

## Purpose
Configures the Google Benchmark external project used by libc++ benchmark tests.

## Important APIs/Data Structures
Defines `BENCHMARK_COMPILE_FLAGS` and `BENCHMARK_CXX_LIBRARIES`, then calls `ExternalProject_Add(google-benchmark)` with compiler paths, libc++ include/library paths, build type, install prefix, and benchmark options.

## Control Flow
The script assembles compile/link flags to force Google Benchmark to use the just-built libc++, adds target-specific and ABI paths when needed, chooses libraries, configures the external project, and adds it to `cxx-test-depends`.

## Dependencies
Depends on CMake `ExternalProject`, LLVM third-party benchmark sources, libc++ build targets, generated include directories, sanitizer flags, and ABI library settings.

## Integration Points
Activated from the test CMake file when benchmarks are included and supplies benchmark infrastructure for lit benchmark mode.

## Risks
RPATH or library-path mistakes can benchmark the host library instead of the just-built libc++. ExternalProject cache arguments must stay synchronized with the runtime build.

## Test/Build Signals
Signals include successful `google-benchmark` configure/build/install and benchmark dry-run behavior under `check-cxx`.
