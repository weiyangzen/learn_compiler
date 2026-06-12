# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/tests/CMakeLists.txt

## Purpose
This CMake file defines sanitizer_common unit test sources, headers, compile/link flags, per-architecture test libraries, normal unit test executables, a Linux nolibc test, and Android-specific test binaries.

## Important APIs/Data Structures
Important CMake APIs include `clang_compiler_add_cxx_check()`, `filter_available_targets()`, `add_sanitizer_common_lib()`, `get_sanitizer_common_lib_for_arch()`, `add_sanitizer_tests_for_arch()`, `generate_compiler_rt_tests()`, `clang_compile()`, and `add_compiler_rt_test()`.

## Control Flow
Configuration selects supported architectures, assembles common unit test sources and headers, builds shared compile/link flag lists, creates `SanitizerUnitTests`, builds arch-specific sanitizer_common static libraries from runtime object targets, then generates test executables for each arch when tests can run. Android receives a direct `SanitizerTest` executable path.

## Dependencies
It depends on CompilerRT CMake helpers, gtest/gmock sources and flags, sanitizer runtime object targets, platform variables such as Apple/MSVC/MinGW/Android, and system libraries such as pthread, rt, dl, log, bsd, libc++, and libm when available.

## Integration Points
This is the build entry point for the sanitizer_common unit test suite and validates the runtime components researched in this group, including allocators, atomics, common utilities, type traits, vectors, and platform code.

## Risks
Architecture filtering and platform-specific flags can accidentally skip coverage. Some tests are sensitive to stack size, debug build speed, address-space size, and Android or Apple deployment constraints. The nolibc test only applies to Linux x86_64.

## Test/Build Signals
Build signals include `SanitizerUnitTests`, `Sanitizer-<arch>-Test`, optional `Sanitizer-<arch>-Test-Nolibc`, and Android `SanitizerTest` targets. Runtime signal is the generated gtest suite passing on supported targets.
