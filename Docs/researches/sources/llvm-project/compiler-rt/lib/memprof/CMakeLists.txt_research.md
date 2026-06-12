# Research: sources/llvm-project/compiler-rt/lib/memprof/CMakeLists.txt

## Purpose
Defines the compiler-rt build graph for the MemProfiler runtime. It groups core, C++ operator, and preinit sources, declares headers, configures flags and dynamic-link dependencies, and emits static and shared runtime libraries.

## Important APIs/Data Structures
Important build variables and APIs include `MEMPROF_SOURCES`, `MEMPROF_CXX_SOURCES`, `MEMPROF_PREINIT_SOURCES`, `MEMPROF_HEADERS`, `MEMPROF_CFLAGS`, `MEMPROF_DYNAMIC_DEFINITIONS`, `MEMPROF_DYNAMIC_LIBS`, `add_compiler_rt_object_libraries`, `add_compiler_rt_runtime`, `add_sanitizer_rt_version_list`, and `add_sanitizer_rt_symbols`.

## Control Flow
The build flow creates object libraries for dynamic, static core, C++ new/delete, preinit, and version-script dummy objects. It then registers the `memprof` component, builds static `clang_rt.memprof`, `clang_rt.memprof_cxx`, and `clang_rt.memprof-preinit`, and loops over supported architectures to build the shared runtime with version scripts and optional symbol files.

## Dependencies
Depends on compiler-rt CMake helpers, sanitizer common object libraries, interception runtime, unwind/C++ ABI libraries, and optional system libraries `dl`, `rt`, `m`, `pthread`, and `log`.

## Integration Points
Integrates every listed MemProf source into compiler-rt packaging and test inclusion. It is the build-time connection between runtime code, public symbols, and target architecture selection through `MEMPROF_SUPPORTED_ARCH`.

## Risks
Risks include source/header list drift, dynamic/static flag mismatches, version-script dependency ordering, missing platform libraries, and divergent behavior between static and shared runtimes. The commented symbolizer-internal object notes a known hang risk.

## Test/Build Signals
Build signals are successful creation of object libraries and runtime targets for each supported arch. Test signals include `COMPILER_RT_INCLUDE_TESTS` adding the `tests` subdirectory and symbol/version-list generation when `SANITIZER_USE_SYMBOLS` is enabled.

