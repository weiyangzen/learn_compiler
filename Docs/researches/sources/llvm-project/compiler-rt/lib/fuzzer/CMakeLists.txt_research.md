# Research: sources/llvm-project/compiler-rt/lib/fuzzer/CMakeLists.txt

## Purpose
This CMake file defines how compiler-rt builds libFuzzer object libraries and static runtimes. It gathers the core sources and headers, configures compiler flags, creates `clang_rt.fuzzer`, `clang_rt.fuzzer_no_main`, and `clang_rt.fuzzer_interceptors`, and optionally wires in tests.

## Important APIs and Data Structures
The central variables are `LIBFUZZER_SOURCES`, `LIBFUZZER_HEADERS`, `LIBFUZZER_CFLAGS`, and `LIBFUZZER_DEPS`. Build entry points are compiler-rt CMake functions such as `add_compiler_rt_component`, `add_compiler_rt_object_libraries`, `add_compiler_rt_runtime`, `add_custom_libcxx`, and the local `partially_link_libcxx` macro.

## Control Flow
CMake first lists source/header membership and checks whether `thread_local` compiles. It derives libFuzzer CFLAGS from common compiler-rt flags, libc++ availability, sanitizer-coverage suppression, frame-pointer settings, and MSVC/thread-local quirks. It then builds object libraries for the runtime, main, and interceptors, packages them into static runtimes, and on Android/Linux/Fuchsia with compiler-rt-provided libc++ builds an ABI-isolated libc++ and partially links it into the runtimes.

## Dependencies
The file depends on compiler-rt's build system variables for supported OS/architectures, common flags, libc++/libc++abi paths, arch target flags, `CMAKE_AR`, `CMAKE_OBJCOPY`, and optional `cxx-headers`. It includes `../../include` for sanitizer public headers.

## Integration Points
This is the build integration point for every listed libFuzzer implementation file. Downstream compiler-rt runtime packaging consumes the object libraries, while `FuzzerMain.cpp` distinguishes the full `clang_rt.fuzzer` runtime from `clang_rt.fuzzer_no_main`.

## Risks
Incorrect source lists can silently omit platform-specific implementations. The special libc++ merge path is linker/toolchain sensitive and uses hidden-symbol localization to avoid ABI conflicts. Failing to disable sanitizer coverage for libFuzzer itself could instrument the engine and distort fuzzing signals.

## Test and Build Signals
Signals include successful object library generation for each supported arch, creation of the three static runtimes, successful `thread_local` fallback behavior, libc++ merge commands succeeding where enabled, and `add_subdirectory(tests)` running when `COMPILER_RT_INCLUDE_TESTS` is true.
