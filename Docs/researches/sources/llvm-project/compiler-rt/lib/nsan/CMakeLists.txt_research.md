# Research: sources/llvm-project/compiler-rt/lib/nsan/CMakeLists.txt

## Purpose
This CMake file defines the NumericalStabilitySanitizer runtime component, object libraries, static and shared runtime outputs, and optional test subdirectory inclusion.

## Important APIs/Data Structures
The main CMake variables are `NSAN_SOURCES`, `NSAN_PREINIT_SOURCES`, `NSAN_HEADERS`, `NSAN_CFLAGS`, `NSAN_DYNAMIC_CFLAGS`, `NSAN_COMMON_RUNTIME_OBJECT_LIBS`, and `NSAN_DYNAMIC_LIBS`. It uses compiler-rt helper commands such as `add_compiler_rt_component`, `add_compiler_rt_object_libraries`, `add_compiler_rt_runtime`, `append_rtti_flag`, `append_list_if`, and `add_sanitizer_rt_version_list`.

## Control Flow
The file declares sources and headers, derives common/dynamic flags, builds a dynamic object library unconditionally, builds static/preinit/dummy object libraries on non-Apple platforms, creates the static `clang_rt.nsan` runtime, and then creates non-Apple shared runtimes per supported architecture. Version-script generation is conditional on linker support. Test inclusion is gated by `COMPILER_RT_INCLUDE_TESTS`.

## Dependencies
NSan links sanitizer common, interception, common libc, coverage, symbolizer, internal symbolizer, UBSan, unwinder, C++ ABI, and platform libraries such as `dl`, `rt`, `m`, and `pthread` when available.

## Integration Points
This file is the build integration point between NSan runtime sources and the compiler-rt runtime packaging model. It also wires `nsan.syms.extra` into shared runtime symbol visibility when version scripts are supported.

## Risks
Architecture and platform gating is critical. Missing source/header entries can silently omit runtime features; incorrect object library composition can break static vs shared runtime initialization; version-script dependency handling relies on a dummy source to produce a real Ninja dependency.

## Test/Build Signals
Successful generation of `clang_rt.nsan` static and shared runtimes across `NSAN_SUPPORTED_ARCH` is the primary build signal. If `COMPILER_RT_INCLUDE_TESTS` is enabled, `lib/nsan/tests` provides additional unit-test build coverage.
