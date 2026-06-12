# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/CMakeLists.txt

## Purpose
Defines compiler-rt sanitizer_common object libraries, source groupings, headers, platform flags, Windows thunks, tests, and optional symbolizer subdirectory.

## Important APIs/Data Structures
Key source lists are `SANITIZER_SOURCES_NOTERMINATION`, `SANITIZER_SOURCES`, `SANITIZER_NOLIBC_SOURCES`, `SANITIZER_LIBCDEP_SOURCES`, `SANITIZER_COVERAGE_SOURCES`, and `SANITIZER_SYMBOLIZER_SOURCES`. Header list `SANITIZER_IMPL_HEADERS` includes allocator, coverage, platform, interceptor, symbolizer, and utility headers. Build outputs include `RTSanitizerCommon`, `RTSanitizerCommonNoTermination`, `RTSanitizerCommonNoLibc`, `RTSanitizerCommonLibc`, `RTSanitizerCommonCoverage`, `RTSanitizerCommonSymbolizer`, and no-weak-hooks variants.

## Control Flow
The file assembles source/header lists, applies MSVC/Haiku/platform CFLAGS and no-RTTI settings, sets definitions, creates object libraries for common runtime variants, creates Windows runtime thunk object libraries when `WIN32`, adds tests when enabled, creates imported empty internal symbolizer object libraries per arch, and adds the symbolizer subdirectory when internal symbolizer support is enabled.

## Dependencies
Depends on compiler-rt CMake helper macros, sanitizer supported OS/arch variables, platform feature variables, and many source files outside this work item. It is consumed by sanitizer runtimes such as RTSan through object library dependencies.

## Integration Points
RTSan CMake links `RTSanitizerCommon`, `RTSanitizerCommonLibc`, `RTSanitizerCommonCoverage`, and `RTSanitizerCommonSymbolizer`. Other sanitizer runtimes share the same object libraries.

## Risks
Source lists must stay synchronized with actual files and runtime dependency boundaries. The NoLibc/NoTermination/NoHooks variants are easy to break by adding a source to the wrong list. Windows thunk flags and MSVC runtime choices are platform-sensitive.

## Test/Build Signals
Full compiler-rt sanitizer builds across supported architectures are the main signal. Enabling `COMPILER_RT_INCLUDE_TESTS` should add sanitizer_common tests; enabling `COMPILER_RT_ENABLE_INTERNAL_SYMBOLIZER` should build symbolizer internals.

