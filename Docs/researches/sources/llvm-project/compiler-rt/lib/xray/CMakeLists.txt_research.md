# Research: sources/llvm-project/compiler-rt/lib/xray/CMakeLists.txt

## Purpose

`xray/CMakeLists.txt` assembles the XRay runtime across common code, logging modes, profiling mode, architecture trampolines, DSO support, headers, and tests.

## Important APIs and Data Structures

It defines source groups such as `XRAY_SOURCES`, `XRAY_FDR_MODE_SOURCES`, `XRAY_BASIC_MODE_SOURCES`, `XRAY_PROFILING_MODE_SOURCES`, per-architecture source lists, `XRAY_IMPL_HEADERS`, `XRAY_ALL_SOURCE_FILES`, flags/definitions, object libraries, static/shared runtimes, and the `xray` component.

## Control Flow

CMake collects common and arch-specific sources, derives absolute source lists for tests, applies include paths/flags/definitions, creates compiler-rt runtime object libraries and final runtime targets, then conditionally adds tests.

## Dependencies

It depends on compiler-rt CMake helper functions, supported architecture variables, sanitizer common/unwinder/C++ link libraries, assembly trampolines, and all XRay mode implementation files.

## Integration Points

This is the build graph root for the XRay runtime used by Clang's `-fxray-instrument` support and by XRay unit/lit tests.

## Risks

Arch source lists must stay aligned with actual trampoline/patch implementations. PIC/DSO definitions and preinit toggles are platform-sensitive. Adding headers/sources without updating aggregate lists can break tests or install behavior.

## Test and Build Signals

Build signals include generated `clang_rt.xray*` runtimes for supported archs, successful architecture-specific assembly compilation, and test subdirectories being added when `COMPILER_RT_INCLUDE_TESTS` is enabled.
