# Research: sources/llvm-project/compiler-rt/lib/asan/CMakeLists.txt

## Purpose

`lib/asan/CMakeLists.txt` defines how compiler-rt builds AddressSanitizer runtime object libraries, static/shared runtime libraries, platform thunks, resource files, AIX symbol configs, scripts, and tests.

## Important APIs/Data Structures

Important CMake variables include `ASAN_SOURCES`, `ASAN_CXX_SOURCES`, `ASAN_STATIC_SOURCES`, `ASAN_PREINIT_SOURCES`, `ASAN_HEADERS`, `ASAN_CFLAGS`, `ASAN_DYNAMIC_CFLAGS`, `ASAN_DYNAMIC_LINK_FLAGS`, `ASAN_DYNAMIC_DEFINITIONS`, `ASAN_DYNAMIC_LIBS`, and `ASAN_COMMON_RUNTIME_OBJECT_LIBS`. Main build macros are `add_compiler_rt_object_libraries()`, `add_compiler_rt_component()`, `add_compiler_rt_runtime()`, `add_sanitizer_rt_version_list()`, `add_sanitizer_rt_symbols()`, `add_compiler_rt_resource_file()`, and `add_compiler_rt_cfg()`.

## Control Flow

CMake builds dynamic and, on non-Apple platforms, static ASan object libraries from source lists, adds extra assembly sources where supported, sets MSVC and platform-specific flags, then creates platform-specific runtime libraries. Apple builds shared `clang_rt.asan` and static support with weak symbols; non-Apple builds static runtimes, a dynamic shared runtime except on AIX, Windows thunk libraries, version scripts, optional symbol archives, the ignorelist resource, AIX symbol config files, scripts, and tests when enabled.

## Dependencies

The file depends on compiler-rt CMake helper macros, sanitizer common flags/link libraries, interception, sanitizer_common, lsan, ubsan, optional ubsan C++ runtime, platform feature variables, and platform libraries such as `dl`, `rt`, `m`, `pthread`, `log`, or MinGW libraries.

## Integration Points

This is the ASan runtime build entry point reached from `lib/CMakeLists.txt`. It wires ASan into Clang's shipped `clang_rt.*` runtime naming scheme and exposes `asan_ignorelist.txt`, scripts, and tests.

## Risks

The file has many platform-specific branches: MSVC hotpatch/NOICF settings, Android global-group linkage, Apple weak symbols, Linux/x86_64 static assembly, Windows thunks, and AIX static-only handling. Link order and object-library composition are critical for sanitizer interceptors and version scripts.

## Test/Build Signals

Configuration should produce expected `asan` component targets for each supported architecture. Build signals include static and dynamic ASan runtimes linking, Windows thunk targets when applicable, AIX config files installing, version scripts generated when supported, and `check-asan` being available when tests are included.
