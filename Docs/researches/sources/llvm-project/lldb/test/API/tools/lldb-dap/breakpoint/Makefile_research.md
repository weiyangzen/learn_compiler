# Research: sources/llvm-project/lldb/test/API/tools/lldb-dap/breakpoint/Makefile

## Purpose
This Makefile describes the build fixture for the lldb-dap `breakpoint` test area, supporting tests for breakpoint placement, verification, logpoint, exception, and function-breakpoint behavior. It declares which C/C++ sources, shared libraries, compiler flags, linker flags, or sanitizer settings the API harness should use.

## Important APIs/data structures
- Build variables: `CXX_SOURCES=main-copy.cpp`, `LD_EXTRAS=-Wl,-rpath "-Wl,$(shell pwd)"`, `USE_LIBDL=1`, `DYLIB_ONLY=YES DYLIB_C_SOURCES=other-copy.c DYLIB_NAME=other`.
- Custom rules/targets: `a.out`, `other-copy.c`, `main-copy.cpp`, `libother`.
- Included make fragments: `Makefile.rules`.

## Control flow
- The test harness reads these variable assignments, expands any custom targets, and then delegates common compilation/linking behavior to included rules.
- Custom targets add prerequisite ordering or artifact generation before the default executable is considered ready.

## Dependencies
- Declared dependencies/settings: `CXX_SOURCES` -> `main-copy.cpp`; `LD_EXTRAS` -> `-Wl,-rpath "-Wl,$(shell pwd)"`.
- The common build behavior is externalized through the included Makefile fragments named in this file; this report does not inspect those external fragments.

## Integration points
- Integrates with LLDB API tests by producing the executable, shared library, sanitizer build, or support artifact that the neighboring DAP tests launch or inspect.
- Variables such as `C_SOURCES`, `CXX_SOURCES`, `DYLIB_*`, `LD_EXTRAS`, and sanitizer flags are the contract between the fixture source files and the test runner build system.

## Risks
- dynamic-library and rpath settings can be platform-sensitive.
- libdl usage assumes dynamic-loader support from the target platform.

## Test/build signals
- Build signal is successful expansion of `CXX_SOURCES`, `LD_EXTRAS`, `USE_LIBDL`, `DYLIB_ONLY` followed by the common test build rules without missing-source or link errors.
- Test signal comes from the neighboring Python DAP tests successfully launching or using the produced artifact.
