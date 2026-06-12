# Research: sources/llvm-project/compiler-rt/lib/memprof/tests/CMakeLists.txt

## Purpose
Defines the CMake build for MemProf unit tests, including compiler flags, MemProf test sources, sanitizer_common runtime objects, and per-architecture test generation.

## Important APIs/Data Structures
Important CMake variables are `MEMPROF_UNITTEST_CFLAGS`, `MEMPROF_SOURCES`, `MEMPROF_UNITTESTS`, `MEMPROF_UNITTEST_LINK_FLAGS`, `MEMPROF_UNITTEST_DEPS`, and `MEMPROF_UNITTEST_LINK_LIBRARIES`. The main macro is `add_memprof_tests_for_arch(arch)`, which creates `RTMemProfTest.${arch}` and invokes `generate_compiler_rt_tests`.

## Control Flow
The script configures flags and source lists, declares `MemProfUnitTests`, and, only when host execution is supported and the default target arch is MemProf-supported, iterates the default target arch list and calls `add_memprof_tests_for_arch`.

## Dependencies
Uses compiler-rt CMake helpers `CompilerRTCompile` and `CompilerRTLink`, gtest/gmock flags, sanitizer test flags, sanitizer_common object libraries, unwinder link libraries, optional `-ldl`, `pthread` on non-Windows, and optional libc++ headers.

## Integration Points
Connects MemProf raw-profile and MIB map implementation files with test drivers `histogram_encoding.cpp`, `rawprofile.cpp`, and `driver.cpp`. It plugs the tests into compiler-rt's `MemProfUnitTests` aggregate target.

## Risks
The unit tests manually link sanitizer_common object libraries; missing an object library can produce link-only failures. Tests only run on the host/default target, so cross-arch build coverage may not imply execution coverage. Header globbing can hide dependency drift.

## Test/Build Signals
Primary signal is successful generation and execution of `MemProf-${arch}-UnitTest` under `MemProfUnitTests`. CMake gating depends on `COMPILER_RT_CAN_EXECUTE_TESTS`, `COMPILER_RT_DEFAULT_TARGET_ARCH`, and `MEMPROF_SUPPORTED_ARCH`.
