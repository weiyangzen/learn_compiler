# Research: sources/llvm-project/compiler-rt/lib/gwp_asan/CMakeLists.txt

## Purpose
This CMake file defines the compiler-rt GWP-ASan component, its runtime/object libraries, optional parser/backtrace/signal-handler libraries, compile flags, and unit-test subdirectory wiring.

## Important APIs/Data Structures
The important build variables are `GWP_ASAN_SOURCES`, `GWP_ASAN_HEADERS`, `GWP_ASAN_CFLAGS`, `GWP_ASAN_OPTIONS_PARSER_SOURCES`, `GWP_ASAN_BACKTRACE_HEADERS`, and `GWP_ASAN_SEGV_HANDLER_HEADERS`. It creates `clang_rt.gwp_asan`, `RTGwpAsan`, `RTGwpAsanOptionsParser`, `RTGwpAsanBacktraceLibc`, `RTGwpAsanSegvHandler`, and `RTGwpAsanBacktraceSanitizerCommon`.

## Control Flow
The script registers the component, sets common include directories and source lists, normalizes C++ flags for `-nostdinc++`, then loops over `GWP_ASAN_SUPPORTED_ARCH` to build static runtimes. It separately adds object libraries for allocator embedders and optional helpers, then includes tests when `COMPILER_RT_INCLUDE_TESTS` is enabled.

## Dependencies
It depends on compiler-rt CMake helper functions, sanitizer common flags/libraries, supported-architecture variables, pthread support, and platform-specific POSIX source files for the default runtime.

## Integration Points
Supporting allocators consume the object libraries, while sanitizer runtimes can link optional parser, backtrace, and signal-handler pieces. The test directory consumes `RTGwpAsan` and sanitizer-common object libraries.

## Risks
The flags intentionally remove C++ standard library dependencies with `-nostdinc++`, `-fno-rtti`, and `-fno-exceptions`; adding C++ library usage to runtime sources can break embedders. The listed sources are POSIX-oriented in this file, while Fuchsia sources are represented mainly through headers or separate build selection.

## Test/Build Signals
Successful configuration/build produces GWP-ASan runtime archives and object libraries for supported architectures. Enabling `COMPILER_RT_INCLUDE_TESTS` should expose the `tests` subdirectory and `GwpAsanUnitTests` target.
