# Research: sources/llvm-project/libunwind/src/CMakeLists.txt

## Purpose
This CMake file builds the libunwind runtime libraries from C++, C, assembly sources, and headers.

## Important APIs/Data Structures
It defines source lists (`LIBUNWIND_CXX_SOURCES`, `LIBUNWIND_C_SOURCES`, `LIBUNWIND_ASM_SOURCES`, `LIBUNWIND_HEADERS`), library flags, object libraries `unwind_shared_objects` and `unwind_static_objects`, shared/static libraries `unwind_shared` and `unwind_static`, meta-target `unwind`, and install targets.

## Control Flow
CMake assembles sources and headers, adds platform libraries (`dl`, `pthread`, Haiku libs, MinGW libs), checks required compiler support for shared builds, converts flag lists to strings, applies per-language flags, disables implicit C++ runtime libraries, creates shared and static object libraries, wraps them in final libraries, and installs enabled artifacts.

## Dependencies
The file depends on variables and macros from top-level libunwind configuration, `WarningFlags`, `unwind-headers`, `runtimes-libc-headers`, `runtimes-libc-shared`, and `runtimes-libc-static`.

## Integration Points
This is where public headers from `include` and internal implementation files become runtime libraries consumed by toolchains and tests.

## Risks
Libunwind uses C++ implementation code but intentionally avoids runtime C++ library dependencies, so flag and link settings are delicate. Object library reuse between shared/static builds must preserve PIC, visibility, and compile definitions correctly.

## Test/Build Signals
Building `unwind_shared`, `unwind_static`, and `unwind` validates source and link configuration. Install targets validate component wiring.
